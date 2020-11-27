## Summary

The "Execution environment" is a pod executing in the same K8S cluster as OSM, which
* Exposes a grpc interface that LCM is able to invoke, for the execution of primitives
* Includes some python code in a specific directory that implements those primitives

## Execution Environment

The code of the base docker container implementing the EE API front-end is in `https://osm.etsi.org/gitlab/vnf-onboarding/docker-api-fe`.

The start script of the container executes vnf/install.sh, which typically updates the software, and then starts the front-end python. The EE specific code, implementing the primitives is in vnf/vnf_ee.py.

In Helm charts other than the base, the install.sh and vnf_ee.py files are used to populate a K8S configmap that is mounted in a location overriding the baseline files, thus implementing the specific functionality.

## SNMP Execution environment

The SNMP execution environment includes a pod like that, plus a SNMP exporter pod. The configuration of SNMP exporter is generated when the primitive `generate_snmp` is invoked. The SNMP MIB files and `generator.yml` file that are required for the generation of the SNMP exporter configuration are included in the VNF package, in the snmp directory. The result of that configuration is a snmp.yml file that is shared between pods. LCM is in charge of generating the prometheus scrape configuration from a template also provided with the VNF package and applying that to prometheus. This is being changed in order to decouple LCM and Prometheus.