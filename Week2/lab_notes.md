 # IT 123 – Week 2 Lab Notes
## Installing and Configuring Windows & Linux Virtual Machines in VirtualBox

### Part 1 – Windows Server VM
- VM Name: Windows_Server
- RAM: 4096 MB
- CPU: 2 Cores
- Storage: 50 GB (Dynamically allocated VDI)
- Network: NAT/Bridged Adapter
- Snapshot taken: "Clean Install – Windows Server"

### Part 2 – Ubuntu Server VM
- VM Name: Ubuntu_Server
- RAM: 2048 MB
- CPU: 2 Cores
- Storage: 30 GB (Dynamically allocated VDI)
- Network: NAT (Intel PRO/1000 MT Desktop Adapter), IP: 10.0.2.15
- Username: `student` (Note: `admin` is a reserved system username in Ubuntu and cannot be used)
- OpenSSH Server: Installed and verified active/running
  - Verified with: `sudo systemctl status ssh`
  - Result: active (running), listening on port 22
- Snapshot taken: "Clean Install – Ubuntu Server"

### Deviations from Guide
- Used username `student` instead of `admin` (Ubuntu reserves `admin` as a system group name)
- Used simplified password after initial login issues with special characters

### Part 3 – Organization
- Created folder: `it123-labs/VMs/`
- Screenshots and notes stored in `Week2/`