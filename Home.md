# OperationsCenter
> Bring it!

I've always enjoyed flirting with DevOps ideas, but as a software engineer there is very little you can do to prepare yourself for the scale that commercial software works at. Until I met the homelabbing world.

I've never been the engineer of the hardware kind. There is a long running joke that a neighbour would ask you "are you a software engineer? Yeah? Can you fix my computer?". I really can't. A mix of wanting to learn more about computer internals and deep admiration of cloud and deployment systems I saw at Visa (my old employer) is the main inspiration I'm doing this.

## Objective
- To build and maintain a stable hardware platform.
- To build a software platform that uses the best of devops principles for deployments/ updates.
- To build a platform that allows me to arrange my life.
- To build a platform that allows me to develop my own solutions

## Machine Specification
### Optiplex 7040 "Milano"
- 32 GBs DDR5 RAM
- 512 GBs SSD storage
- Intel i7 7700
- TP Link AC600 WiFi Card

## Datacenter Level
> Ensure adding the network octets to these IPs

Host Octet | Services
--- | ---
xxx.xxx.xxx.1 | Gateway (Bridge IP)
xxx.xxx.xxx.100-149 | Managed VMs
xxx.xxx.xxx.150-199 | Dev VMs 
xxx.xxx.xxx.200-224 | Managed LXCs
xxx.xxx.xxx.225-250 | Dev LXCs

* All resources will be a part of milanonet. 
* All resources will use DNS 10.0.0.1.
* The host octet should match the Proxmox ID.
* The dev resources are only meant for those that are used on a trial basis. Nothing that is serving a long term feature should be on a dev resource. 

