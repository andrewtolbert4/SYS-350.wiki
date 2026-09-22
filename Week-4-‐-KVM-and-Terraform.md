#Week 4 - KVM and Terraform

## THE BELOW SCREENSHOT SHOWS THE SUCCESSFUL RDP
<img width="930" height="731" alt="Screenshot 2026-09-20 at 9 42 05 PM" src="https://github.com/user-attachments/assets/854a3f34-4e1c-44bf-9c2a-26b17bb51a10" />

## Virt Install to Terraform Cheat Sheet
<img width="805" height="421" alt="Screenshot 2026-09-21 at 9 44 29 PM" src="https://github.com/user-attachments/assets/38b41336-3c18-4c32-a8f7-55318f2d7183" />

### Create the images directory
sudo mkdir -p /opt/images
### Download the Windows Server 2025 image
wget http://192.168.3.205:3000/win2k25.qcow2 -O /opt/images/win2k25.qcow2