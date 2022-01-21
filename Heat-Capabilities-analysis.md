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