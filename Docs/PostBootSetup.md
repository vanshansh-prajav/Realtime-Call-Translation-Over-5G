# 5G Network Environment: Initialization & Setup Guide

This document outlines the volatile configuration required to re-establish the 5G simulation environment after a system reboot.


## 1. Open5GS VM: Core Gateway Setup
The `ogstun` interface acts as the 5G Data Plane gateway. It must be manually recreated to allow the UPF to route traffic.

### **a. Initializing the TUN Interface**
* **Command:** `sudo ip tuntap add name ogstun mode tun`
* **Assign IP:** `sudo ip addr add 10.45.0.1/16 dev ogstun`
* **Bring Online:** `sudo ip link set ogstun up`

### **b. Enabling Kernel Routing**
* `sudo sysctl -w net.ipv4.ip_forward=1`
* `sudo iptables -P FORWARD ACCEPT`
* `sudo iptables -t nat -A POSTROUTING -s 10.45.0.0/16 -o enp0s3 -j MASQUERADE`

### **c. Ensuring Correct DNS**
* `echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf`

---

## 2. UERANSIM VM: Isolation & Virtual Linkage
This phase creates the network "silos" and virtual cabling (veth) required to simulate physical radio link isolation.

### Phase 1: Run intialise file
```bash
sudo ./reboot_set.sh
```
### **OR do it manually**
#### **a: Creating Isolated Namespaces**
* **UE1 Namespace:**
  1. `sudo ip netns add ue1`
  2. `sudo ip netns exec ue1 ip link set lo up`
* **UE2 Namespace:**
  1. `sudo ip netns add ue2`
  2. `sudo ip netns exec ue2 ip link set lo up`

#### **b: Building Virtual Interfaces (veth pairs)**
These commands create the "virtual radio link" between the main VM (gNB) and the isolated namespaces (UEs).

##### **Commands for UE1 (Subnet 192.168.1.x):**
```bash
sudo ip link add veth-ue1 type veth peer name veth-gnb1
sudo ip link set veth-ue1 netns ue1
sudo ip addr add 192.168.1.1/24 dev veth-gnb1
sudo ip netns exec ue1 ip addr add 192.168.1.2/24 dev veth-ue1
sudo ip link set veth-gnb1 up
sudo ip netns exec ue1 ip link set veth-ue1 up
```
##### **Commands for UE2 (Subnet 192.168.2.x):**
```bash
sudo ip link add veth-ue2 type veth peer name veth-gnb2
sudo ip link set veth-ue2 netns ue2
sudo ip addr add 192.168.2.1/24 dev veth-gnb2
sudo ip netns exec ue2 ip addr add 192.168.2.2/24 dev veth-ue2
sudo ip link set veth-gnb2 up
sudo ip netns exec ue2 ip link set veth-ue2 up
```
---


## Phase 2: Configuration & Execution
The gNB must be told to listen on these new "cables," and the UEs must be told to use them.

### **Execution Commands**
**cd \<path_to_UERANSIM_dir\>/UERANSUM**
* **Terminal 1 (Main VM):** `sudo build/nr-gnb -c config/open5gs-gnb.yaml`
* **Terminal 2 (UE1 Namespace):** `sudo ip netns exec ue1 build/nr-ue -c config/open5gs-ue1.yaml`
* **Terminal 3 (UE2 Namespace):** `sudo ip netns exec ue2 build/nr-ue -c config/open5gs-ue2.yaml`

#### **Adding default routes:**
```
sudo ip netns exec ue1 ip route add default dev uesimtun0
sudo ip netns exec ue2 ip route add default dev uesimtun0
echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
```

## 5G End-to-End Connectivity Testing

To verify the data plane path from UE1 to UE2 through the 5G Core, use the following simple ping and packet capture commands across three separate terminals.

### 1. Monitor the Core (GTP-U Tunnel)
Run this on the **Core VM** to watch the encapsulated 5G traffic. *(Replace `enp0s3` with your actual network interface if different).*
```bash
sudo tcpdump -i enp0s3 udp port 2152 -n
```
### 2. Monitor the Receiver (UE2)
Run this on the **RAN VM** to watch traffic arriving directly inside the isolated UE2 network namespace.
```bash
sudo ip netns exec ue2 tcpdump -i uesimtun0 -n
```

### 3. Ping from the Sender (UE1)
Run this on the **RAN VM** to ping UE2 from UE1. *(Replace `10.45.0.x` with UE2's actual 5G IP address).*
```bash
sudo ip netns exec ue1 ping 10.45.0.x
```

### Expected Results
* **UE1 Terminal:** Shows successful, standard ping replies (`64 bytes from 10.45.0.x...`).
* **Core VM Terminal:** Shows UDP traffic on port 2152. This proves the ping is being properly encapsulated inside the 5G GTP-U tunnel, rather than bypassing the core.
* **UE2 Terminal:** Shows the raw ICMP echo requests arriving and replies leaving on the `uesimtun0` interface.
