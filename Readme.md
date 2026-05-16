# 5G SA MEC Simulation: Multi-UE & Edge Translation Environment

## Overview
This repository contains the documentation, scripts, and applications required to set up a fully isolated 5G Standalone (SA) architecture using **Open5GS** (5G Core) and **UERANSIM** (5G RAN) specifically designed for **real-time edge translation**. 

By forcing user traffic to break out locally at the 5G edge (MEC), this environment facilitates sub-second, cross-lingual voice and text communication between multiple User Equipments (UEs) without routing traffic through the public internet.

### Comprehensive Report 
For a deep dive into the theoretical background, architectural decisions, and detailed step-by-step setup guides, please refer to the **[Full Project Report](./Report/FinalSem_Internship_26__Final_.pdf)** included in this repository.

---

## Deployment & Execution Workflow

Follow these steps in order to bring the network online and start the translation applications.

### Step 1: Installation
**File:** [`Installation`](./Docs/Installation.md)

If you are setting this up for the first time, start here. This document contains all the links to the official documentation, pre-configured OVA files for the Virtual Machines, and initial VM setup instructions.

### Step 2: Post Boot Startup
**File:** [`Post Boot Setup`](./Docs/PostBootSetup.md)

Because Linux namespaces and virtual network interfaces are volatile, you must run the initialization commands in this document **every time the VMs are powered on**.

### Step 3: Running the VMs and Files

Once the VMs are booted and the Post Boot Setup is complete, follow these steps to launch the core services and the UE applications.

#### On the Open5GS VM (Core / MEC Side)
1. **Restart Core Services:** Ensure all 5G core network functions are refreshed with the new network state.
   ```bash
   sudo systemctl restart open5gs.*
   ```

2. **Start the IP Registry:** Run the registry script to map UE IP addresses to their IMSI numbers.
   ```bash
   python3 registry.py
   ```

3. **Start the Edge Translator:** Activate the MEC virtual environment and boot the translation server. You must specify the translation engine using the `--mode` flag or if not then it will default to google.
   ```bash
   source mec_env/bin/activate
   python3 translation_n.py --mode [google | m2m | m2m_ct2 | none]
   ```
   
   * **Modes:**
     * `google`: Online translation using Google Translator API.
     * `m2m`: Offline translation using Meta's massive M2M-100 model.
     * `m2m_ct2`: Optimized offline translation using M2M-100 with INT8 Quantization (CTranslate2).
     * `none`: Baseline pass-through (No translation).

#### On the UERANSIM VM (RAN / UE Side)
You can launch the UE application manually or via the provided shell script.

* **Option A: Automated Launch (Recommended)**
  Run the start script with `sudo` to automatically fire up two isolated UE application instances.
  ```bash
  sudo ./start.sh
  ```

* **Option B: Manual Launch**
  Run the application manually twice (in separate terminals/namespaces) if you need granular control.
  ```bash
  python3 vapk.py <name>
  ```

![Image](./Images/image.png)

**Using the `vapk.py` Application:**
1. **Register:** Enter your IMSI number in the 'My Number' field and click register to register the device on the network.
2. **Language Selection:** Use the "My Languages" button to set your local language.
3. **Target Number:** Enter the registered IMSI of the target UE you wish to communicate with.
4. **Call/End Call:** To initiate or terminate call
5. **Communicate:** * Type in the text box to send written messages.
   * Use the **Push-to-Talk** button to record and send voice statements, which will be translated and played back on the receiving UE.
