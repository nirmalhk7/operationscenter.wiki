> Ensure adding the network octets to these IPs

# Datacenter Level

Host Octet | Services
--- | ---
xxx.xxx.xxx.1 | Gateway (Bridge IP)
xxx.xxx.xxx.110-149 | Managed VMs
xxx.xxx.xxx.150-199 | Dev VMs 
xxx.xxx.xxx.200-224 | Managed LXCs
xxx.xxx.xxx.225-250 | Dev LXCs

* All resources will be a part of milanonet. 
* All resources will use DNS 10.0.0.1.
* The host octet should match the Proxmox ID.
* The dev resources are only meant for those that are used on a trial basis. Nothing that is serving a long term feature should be on a dev resource. 

