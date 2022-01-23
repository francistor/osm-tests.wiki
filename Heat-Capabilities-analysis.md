## Basic commands

```
# Deploy. -t <template> <stack-name>
openstack stack create -t heat.yaml my-machine

# List stacks
openstack stack list

# List resources in a stack
openstack stack resource list my-machine

# Show a specific resource
openstack stack resource show my-machine my-resource

# Update the stack
openstack stack update -t heat.yaml my-machine

# Get the output
openstack stack output show my-stack instance_ip_addr
```

## Experimentation template

### Booting from a volume

First, the volume is created
```
bootable-volume:
  type: OS::Cinder::Volume
  properties:
    size: 5
    image: ubuntu18.04
    name: bootable-volume
```

Then, the server is created with a property called block_device_mapping.

```
block_device_mapping:
- device_name: vda
  volume_id:  { get_resource: bootable-volume }
  delete_on_termination: false
```

The problem here is that when doing an update of the server that requires re-creating it, since it first creates the new instance and then it deletes the old one, the whole operation fails because the volume is in use. The workaround is to delete the server instance manually, for example doing a first update of the template without that resource.

### Day-0 management scripts

Boot time management scripts may be introduced with a syntax as shown below. In the following snippet a user_data element with `str_replace` is used, so that the contents of the script may be changed with the IP address of another server, which is retrieved using a `get_attr` intrinsic function.

```
properties:
  [...]
  user_data:
    str_replace:
      template: |
        #!/bin/bash
        echo "$manager_ip" | cat > init.txt
      params:
        $manager_ip: { get_attr: [manager-instance, networks, external, 1] }
```

### Waiting and getting output from the initialization scripts

The key elements to use here are, first, the wait_handle, that may be retrieved as an attribute and has a curl_cli property with the code that may be embedded in the script for signalling the condition and passing data

```
wait_handle:
  type: OS::Heat::WaitConditionHandle

user_data:
  str_replace:
    template: |
      #!/bin/bash
      echo "$STARTING" | cat > init.txt
      wc_notify --data-binary '{"status": "SUCCESS", "reason": "signal3", "data": "identifier00"}' >> init.txt
      echo "changed"
      echo "$FINISHED" | cat >> init.txt
    params:
      $STARTING: starting
      $FINISHED: finished
      wc_notify: { get_attr: [wait_handle, curl_cli] }
```

This code will wait for the notification to happen (notice the count attribute, if needed to wait for more than one)

```
wait_condition:
  type: OS::Heat::WaitCondition
  properties:
    handle: {get_resource: wait_handle}
    count: 1
    timeout: 300
```

And the result of the notification can be retrieved with the following code. There is the issue that the format is a JSON, instead of a clean single string (TODO). Here it is used as output, but could be used by another script. There is another limitation, related to the fact that the instance in which the script is running requires access to the identity API endopoint, which may be a security issue.

```
outputs:
[...]
  wc_data:
    value: { get_attr: [wait_condition, data] }
```

### Creating a server farm

The number of instances can be updated. If it goes down, the server deleted is the last one created
```
  data-instances:
    type: OS::Heat::ResourceGroup
    depends_on: manager-instance
    properties:
      count: 1
      resource_def:
        type: OS::Nova::Server
        properties:
          [...]
```

### Updates

After stack creation, if for instance the flavor of the manager instance is modified, and then an update command is issued, the instance is updated. No change in IP addressing happens.

If an instance is marked as unhealthy using `Openstack stack resource mark unhealthy <stack-name> <resource-name>`, it is recreated. There are two issues here, to be investigated further:
* If the instance has a persistent volume, the update fails for the reason described above.
* There does not seem to be a way to mark unhealthy only one instance in a `ResourceGroup`.

If an instance is re-created (possibly after being marked unhealthy and the stack updated), an another resource uses a get_attr (or may be get_resource) for that instance, the dependent resource is also re-created.

### A few tricks to take into account

When one resource refers to another resource, instead of the name it is better to use `{get_resource: ...}`. The reference to the name seems to work at first glance (the instantiation proceeds), but later strange errors may easily happen, reporting that some id does not exist. For instance, the following snippet shows the part where a sub-network referencing a network are created. Curiously enough, the `depends_on` attribute does not have this effect.

```
data-network:
  type: OS::Neutron::Net
  properties:
    name: data-network
    
data-subnetwork:
  type: OS::Neutron::Subnet
  depends_on: data-network
  properties:
    name: data-subnetwork
    cidr: 10.0.10.0/24
    network: { get_resource: data-network }
```


## Full template
```
# Use get_resource for dependencies! Otherwise estrange errors may happen

heat_template_version: 2018-08-31 

description: Example template for experimentation

resources:

  wait_handle:
    type: OS::Heat::WaitConditionHandle

  wait_condition:
    type: OS::Heat::WaitCondition
    properties:
      handle: {get_resource: wait_handle}
      count: 1
      timeout: 300

  heat-security-group:
    type: OS::Neutron::SecurityGroup
    properties:
      name: heat-security-group
      description: >
        Allows icmp and ssh
      rules:
      - {remote_ip_prefix: 0.0.0.0/0, direction: ingress, protocol: icmp}
      - {remote_ip_prefix: 0.0.0.0/0, direction: ingress, protocol: tcp, port_range_min: 22, port_range_max: 22}
      - {remote_ip_prefix: 0.0.0.0/0, direction: ingress, protocol: tcp, port_range_min: 80, port_range_max: 80}

  bootable-volume:
    type: OS::Cinder::Volume
    properties:
      size: 5
      image: ubuntu18.04
      name: bootable-volume

  data-network:
    type: OS::Neutron::Net
    properties:
      name: data-network
      
  data-subnetwork:
    type: OS::Neutron::Subnet
    depends_on: data-network
    properties:
      name: data-subnetwork
      cidr: 10.0.10.0/24
      network: { get_resource: data-network }

  manager-instance:
    type: OS::Nova::Server
    depends_on: bootable-volume
    properties:
      security_groups:
      - heat-security-group
      key_name: my-keypair
      # image: ubuntu18.04
      flavor: m1.tiny
      networks:
      - network: external
      - network: { get_resource: data-network }
      block_device_mapping:
        - device_name: vda
          volume_id:  { get_resource: bootable-volume }
          delete_on_termination: false
      user_data:
        str_replace:
          template: |
            #!/bin/bash
            echo "$STARTING" | cat > init.txt
            wc_notify --data-binary '{"status": "SUCCESS", "reason": "signal3", "data": "identifier00"}' >> init.txt
            echo "changed"
            echo "$FINISHED" | cat >> init.txt
          params:
           $STARTING: starting
           $FINISHED: finished
           wc_notify: { get_attr: [wait_handle, curl_cli] }

  data-instances:
    type: OS::Heat::ResourceGroup
    depends_on: manager-instance
    properties:
      count: 1
      resource_def:
        type: OS::Nova::Server
        properties:
          security_groups:
          - heat-security-group
          key_name: my-keypair
          name: my_server_%index%
          image: ubuntu18.04
          flavor: ds512M
          networks:
          - network: external
          - network: { get_resource: data-network }
          user_data:
            str_replace:
              template: |
                #!/bin/bash
                echo "$manager_ip" | cat > init.txt
              params:
                $manager_ip: { get_attr: [manager-instance, networks, external, 1] }

outputs:
  manager_instance_ip_addr:
    description: IP address of the manager instance
    value: { get_attr: [manager-instance, networks, external, 1] }
  data_instances_ip_addr:
    description: IP address of the data instances
    value: { get_attr: [data-instances, networks] }
  wc_data:
    value: { get_attr: [wait_condition, data] }
```