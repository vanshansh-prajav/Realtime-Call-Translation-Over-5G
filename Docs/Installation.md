# Installation and Setup Guide

This document outlines the requirements and installation procedures for deploying the 5G MEC Edge Translation environment. 

There are two ways to deploy this environment: using the pre-configured Virtual Machine appliances (Recommended) or building the environment manually from scratch.

---

## Method 1: Pre-Configured OVA Deployment (Recommended)

If you are using the provided VirtualBox `.ova` files, **you do not need to perform any manual software installations**. The operating systems, 5G core network, RAN simulators, and all Python translation environments have already been installed, compiled, and configured.

### Download Links
* **[Core VM (OVA)](https://drive.google.com/file/d/1d_mE34M8NWACbY90ireOLXZOQ-lZlmEP/view?usp=sharing)**
* **[RAN VM (OVA)](https://drive.google.com/file/d/1WGCOr0JexzY30LTY4t3GsfTuTKCgwnJb/view?usp=sharing)**

### Setup Instructions
1. Download and install **Oracle VM VirtualBox**.
2. Go to `File > Import Appliance` and import both `.ova` files.
3. In VirtualBox, go to `File > Tools > Network Manager` (or `Preferences > Network`) and ensure a **NAT Network** is created with the CIDR `10.0.2.0/24`.
4. Right-click each imported VM, go to `Settings > Network`, and ensure Adapter 1 is attached to the "NAT Network" you just verified.
5. Boot both VMs. You can immediately proceed to **Step 2: Post Boot Startup** in the main documentation.

---

## Method 2: Manual Installation (From Scratch)

If you are building the environment from standard Ubuntu 24.04 ISOs, you must manually install and compile the 5G infrastructure and machine learning models. Please follow the official documentation for each respective component.

### 1. Hypervisor Configuration

The localized 5G environment is hosted on a Windows 11 physical machine utilizing Oracle VM VirtualBox (Version 7.1.6).

Two distinct Virtual Machines are provisioned using the official **Ubuntu 24.04.4 LTS ISO** file. The hardware resources allocated to each VM are according to their specific needs in the architecture:

* **Core VM (Open5GS & MEC):** Setup with 3-4 CPU cores and 4-6GB of RAM.
* **RAN VM (UERANSIM):** Setup with 3-4 CPU cores and 4-6GB of RAM.

### 2. 5G Core Network (Open5GS)
The core network must be installed on the Core VM alongside MongoDB. 
* **Official Documentation & Setup Guide:** [https://open5gs.org/open5gs/docs/](https://open5gs.org/open5gs/docs/)

### 3. 5G Radio Access Network (UERANSIM)
The gNodeB and UE simulator must be compiled from source on the RAN VM using CMake and standard C++ compilers.
* **Official Wiki & Build Instructions:** [https://github.com/aligungr/UERANSIM/wiki](https://github.com/aligungr/UERANSIM/wiki)

### 4. Edge Translation AI Models
The localized translation server requires the Meta M2M-100 model. This must be downloaded to the MEC server environment.
* **Hugging Face Model Repository (m2m100_418M):** [https://huggingface.co/facebook/m2m100_418M/tree/main](https://huggingface.co/facebook/m2m100_418M/tree/main)

### 5. Python Environment Dependencies

The Python dependencies must be split and installed on their respective Virtual Machines based on their roles in the architecture. It is recommended to use virtual environments (e.g., `mec_env` and `ue_env`) on both machines.

#### On the Core VM (Open5GS)
These libraries are required on the MEC server to run the offline AI translation models, perform INT8 quantization, handle online API fallbacks, and intercept network packets.
```bash
pip install torch transformers sentencepiece deep-translator ctranslate2 scapy
```
#### On the RAN VM (UERANSIM)
These libraries are required strictly by the UE application (vapk.py) to handle the graphical user interface, capture live microphone audio, and synthesize the translated text back into speech. tkinter is typically included with standard Python installations on Ubuntu, but it is explicitly listed here for environments where it may be missing.
```bash
sudo apt-get install python3-tk
pip install SpeechRecognition gTTS
```
#### 6. Changes after Installatiion

**File:** [`Changes to the config files`](./Changes.md)