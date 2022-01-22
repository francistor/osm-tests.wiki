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

```
# Use get_resource for dependencies! Otherwise extrange errors may happen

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