#Week 4 - KVM and Terraform

## THE BELOW SCREENSHOT SHOWS THE SUCCESSFUL RDP
<img width="930" height="731" alt="Screenshot 2026-09-20 at 9 42 05 PM" src="https://github.com/user-attachments/assets/854a3f34-4e1c-44bf-9c2a-26b17bb51a10" />

## Virt Install to Terraform Cheat Sheet
<img width="805" height="421" alt="Screenshot 2026-09-21 at 9 44 29 PM" src="https://github.com/user-attachments/assets/38b41336-3c18-4c32-a8f7-55318f2d7183" />


##Important Tasks in Lab
### Create the images directory
sudo mkdir -p /opt/images
### Download the Windows Server 2025 image
wget http://192.168.3.205:3000/win2k25.qcow2 -O /opt/images/win2k25.qcow2

Run terraform init to download the provider. Your directory now has a working Terraform project with
no resources.

## New Main.tf:
https://github.com/andrewtolbert4/SYS-350/blob/main/TerraformMain.tf

## Directory Screenshot
<img width="499" height="52" alt="Screenshot 2026-09-21 at 10 00 24 PM" src="https://github.com/user-attachments/assets/f1d10ee4-dec3-4fcf-9759-787c32e3a48d" />

## Deploying:
### Initialize (downloads the libvirt provider)
terraform init
### Preview what will be created
terraform plan -var "student_name=atolbert"
### Create the VM (type "yes" when prompted)
terraform apply -var "student_name=atolbert"
### Find the graphics display
virsh vncdisplay atolbert-dc1
### Find the VM's IP address
virsh domifaddr atolbert-dc1

## Managing Multiple VMs:
### Start the domain controller
cd windows-server
terraform init
terraform apply -var "student_name=atolbert"
### In another terminal, start the client
cd windows-client
terraform init
terraform apply -var "student_name=atolbert"
### Destroy only the client (server stays running)
cd windows-client
terraform destroy -var "student_name=atolbert"
### Destroy everything
cd windows-server
terraform destroy -var "student_name=atolbert"
cd ../windows-client
terraform destroy -var "student_name=atolbert"

## Reflection Questions:
### 1. What did you like the most about this exercise?
There wasn't anything particular that I loved about this lab but I do enjoy exploring terraform more.
### 2. 1. What did you like the least about this exercise?
Same on this aspect I have never loved using RDP as I always seem to have some issues with it but did get it working.
