0. Compile - intertwined with Docker at the moment. [docker_setup.sh](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/docker_setup.sh#L111)
   - [Dockerfile](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/Dockerfile) - different stages/images
   - [Makefile](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/Makefile) - targets - docker-build/push, output (artifacts from docker-build), pb (protobuf)
   - [build_bess.sh](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/build_bess.sh) - add any external plugins

1. Bring up containers/processes - [docker_setup.sh](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/docker_setup.sh#L113-L200) or [upf-k8s.yaml](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/upf-k8s.yaml)
   - bessd - fastpath. Blank when it starts.
   - routectl - listen neighbor and route updates from kernel
   - pfcpiface - slowpath. PFCP to gRPC converter
   - web - flask based GUI app backend


   Deprecated
   - cpiface - slowpath. Non-standard ZMQ messages to gRPC converter.

2. Initialize pipeline - [docker_setup.sh](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/docker_setup.sh#L167) or [upf-k8s.yaml](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/upf-k8s.yaml#L132-L135)
   - sets up the module instances and connections as defined in [up4.bess](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/conf/up4.bess)
   - python with [bess syntactic sugar](https://github.com/NetSys/bess/wiki/Writing-a-BESS-Configuration-Script)
   - possible to fold into a single slowpath/controller application (init, routectl, pfcpiface, web) since all of the interaction is behind an API. [example](https://github.com/nimbess/nimbess-agent/blob/7b7dccf7df48b0cfab1606210b0c19c94df240a1/pkg/drivers/bess/bess.go#L273-L363)

3. Handle PFCP
   - [messages](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/pfcpiface/messages.go)
   - [bess fastpath programming](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/pfcpiface/bess.go)
     - [add/del PDR](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/pfcpiface/bess.go#L527-L571) uses [WildcardMatch pb message](https://github.com/NetSys/bess/blob/ae52fc5804290fc3116daf2aef52226fafcedf5d/protobuf/module_msg.proto#L370-L403) matches [pdrLookup/WildcardMatch initializing code](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/conf/up4.bess#L170-L181). 
     - [add/del FAR](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/pfcpiface/bess.go#L627-L655) uses [ExactMatch pb message](https://github.com/NetSys/bess/blob/ae52fc5804290fc3116daf2aef52226fafcedf5d/protobuf/module_msg.proto#L60-L96) matches [farLookup/ExactMatch initializing code](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/conf/up4.bess#L190-L197)

4. Handle ARP/ICMP/hostIP directed packets
   - Previously created BPF module in the pipeline [classifies packets and sends it to a mirror veth interface](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/conf/ports.py#L181-L223). Terminology clash here we mention fastpath/slowpath but it is only limited to whether its processed by BESS or kernel. Kernel packets are injected on DPDK/BESS end of veth and "show up" in kernel on the other end
   - [routectl](https://github.com/omec-project/upf-epc/blob/cf63b02b8fd98dc24acb8e302d718d620cfb7b6c/conf/route_control.py) has a netlink socket to the kernel to look for any neighbor or route update and programs "<iface_name>Routes" module previously initialized
