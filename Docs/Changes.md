# 5G Simulation: Configuration Edits

This document records the specific manual modifications made to the YAML configuration files across the 5G Core (Open5GS) and RAN (UERANSIM) simulators to enable isolated multi-UE communication and Edge Translation.

**Note:** While editing *.yaml* files do not copy and paste as it is really sensitive to irregular spaces and can cause issues.

## 1. UERANSIM VM (RAN)

**Location: \<path_to_UERANSIM_dir\>/UERANSIM/config/**
 - Copy open5gs-ue.yaml to make open5gs-ue1.yaml and open5gs-ue2.yaml

 1. **gNB Configuration (open5gs-gnb.yaml)**
	**Change:** Modified linkIp to allow the gNB to listen on all virtual interfaces (veth) and pointed it to the Core VM IP.
```
	linkIp: 0.0.0.0
	ngapIp: [UERANSIM_VM_IP]
	gtpIp: [UERANSIM_VM_IP]

	amfConfigs:
   		address: [CORE_VM_IP]

```
2. **UE1 Configuration (open5gs-ue1.yaml)**
**Change:** Forced UE1 to use its specific virtual radio link gateway and assigned a static veth address.
```
	address: 192.168.1.2 	#edit this line(add if needed)
	gnbSearchList:
		192.168.1.1
```
3. **UE2 Configuration (open5gs-ue2.yaml)**
**Change:** Created a unique profile for the second UE with a distinct IMSI and isolated network path.
```
	supi: 'imsi-999700000000002'
	
	address: 192.168.2.2
	gnbSearchList:
	  192.168.2.1
```
## 2. Open5GS VM (Core)

**Location:** /etc/open5gs/

1. **AMF Configuration (amf.yaml)**
**Change:** Bound the Access and Mobility Management Function to the network IP so it can communicate with the external gNB.
```
	amf:
	  ngap:
	    addr: [CORE_VM_IP]
```
1. **UPF Configuration (upf.yaml)**
**Change:** Set up the GTP-U binding to receive 5G tunnels.
```
	upf:
	  gtpu:
	    addr: [CORE_VM_IP]
  ```