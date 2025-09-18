# 🚀 VLAN and VTP Configuration Lab

## 📄 Description
A hands-on lab demonstrating VLAN segmentation and centralized VLAN management using VTP in Cisco Packet Tracer.  
This setup reduces manual configuration and ensures consistency across switches in enterprise networks.

---

## 🧪 Lab Overview
- 2 Core Switches (VTP Server Mode)  
- 2 Access Switches (VTP Client Mode)  
- 2 PCs connected to VLANs  
- VLANs: HR (10) & IT (20)  
- VTP Domain: Nour with password authentication  
- Trunk links between switches for VLAN propagation

---

## 📊 Devices and Roles

| Device     | Role         | VTP Mode |
|------------|--------------|----------|
| Core-SW1   | Core Switch  | Server   |
| Core-SW2   | Core Switch  | Server   |
| SW1        | Access Switch| Client   |
| SW2        | Access Switch| Client   |

---

## ⚙️ Configuration Summary

### 🟦 Core-SW1 (VTP Server)
```bash
hostname Core-SW1
vlan 10 
name HR 
vlan 20 
name IT 
vtp mode server 
vtp domain Nour 
vtp password 2000 

interface Gig1/0/1 
 switchport mode trunk 

interface Gig1/0/2 
 switchport mode trunk
```
### 🟦 Core-SW2 (VTP Server)
```bash
hostname Core-SW2
vlan 10 
name HR 
vlan 20 
name IT 
vtp mode server 
vtp domain Nour 
vtp password 2000 

interface Gig1/0/1 
 switchport mode trunk 

interface Gig1/0/2 
 switchport mode trunk 
```
### 🟩 SW1 (VTP Client)
```bash
vtp mode client
vtp domain Nour 
vtp password 2000 

interface fa0/3 
 switchport mode trunk 

interface fa0/1 
 switchport access vlan 20 

interface fa0/2 
 switchport access vlan 10 
```
### 🟩 SW2 (VTP Client)
```bash
vtp mode client
vtp domain Nour 
vtp password 2000 

interface fa0/3 
 switchport mode trunk 

interface fa0/1 
 switchport access vlan 20 

interface fa0/2 
 switchport access vlan 10 
```
---
###💡 Takeaway
- This lab reinforces the importance of centralized VLAN management using VTP.
- It demonstrates how VTP can streamline network operations, reduce errors, and save time in large-scale environments.
![5](https://github.com/user-attachments/assets/204c6ff5-5bff-4658-9b6f-2acae199cd9d)
