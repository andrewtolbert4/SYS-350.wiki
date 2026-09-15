# Intro to Terraform

## Docker Cleanup
### Stop all running containers
docker stop $(docker ps -q)

### Remove all containers
docker rm $(docker ps -aq)

### Remove all images
docker rmi $(docker images -q) -f

### Remove all volumes
docker volume rm $(docker volume ls -q)

### Remove all networks (except default ones)
docker network rm $(docker network ls | grep -v "bridge\|host\|none" | awk '/ / {print $1}')

### Remove all build cache
docker builder prune -a -f

### Nuclear option - remove everything (containers, images, volumes, networks, build cache)
docker system prune -a --volumes -f

## Libvirt Cleanup

### List all VMs (running and stopped)
virsh list --all

### Stop all running VMs
virsh list --running --name | xargs -I {} virsh destroy {}

### Remove all VMs (undefine with associated storage)
virsh list --all --name | xargs -I {} virsh undefine {} --remove-all-storage

### List all virtual networks
virsh net-list --all

### Stop all active networks
virsh net-list --active --name | xargs -I {} virsh net-destroy {}

### Remove all networks
virsh net-list --all --name | xargs -I {} virsh net-undefine {}

### List all storage pools
virsh pool-list --all

### Stop all active pools
virsh pool-list --active --name | xargs -I {} virsh pool-destroy {}

### Remove all storage pools
virsh pool-list --all --name | xargs -I {} virsh pool-undefine {}

### Delete all volumes in default pool
virsh vol-list default | awk 'NR>2 {print $1}' | xargs -I {} virsh vol-delete {} --pool default

### Remove all snapshots for all VMs
virsh list --all --name | xargs -I {} virsh snapshot-list {} --name 2>/dev/null | xargs -I {} virsh snapshot-delete {} {}

### Remove all saved VM states
virsh list --all --name | xargs -I {} virsh managedsave-remove {} 2>/dev/null

### Clean up leftover disk images (careful - this deletes files!)
### rm -rf /var/lib/libvirt/images/*
### rm -rf /var/lib/libvirt/qemu/*

## Nuclear option - remove everything:
### Stop and remove all VMs
virsh list --running --name | xargs -I {} virsh destroy {}
virsh list --all --name | xargs -I {} virsh undefine {} --remove-all-storage

### Remove all networks
virsh net-list --all --name | xargs -I {} virsh net-destroy {} 2>/dev/null
virsh net-list --all --name | xargs -I {} virsh net-undefine {}

### Remove all storage pools and volumes
virsh pool-list --active --name | xargs -I {} virsh pool-destroy {}
virsh pool-list --all --name | xargs -I {} virsh pool-undefine {}

### Clean disk images
sudo rm -rf /var/lib/libvirt/images/*

## Network Bridge Cleanup

### Check if any custom bridges exist
brctl show

### Remove a bridge interface (if you created br0)
sudo ip link set br0 down 2>/dev/null
sudo brctl delbr br0 2>/dev/null

### Remove any VLAN interfaces created
sudo ip link delete enp0s3.100 2>/dev/null
sudo ip link delete br0.100 2>/dev/null

### If you created a Netplan bridged config, remove or revert it
sudo rm -f /etc/netplan/01-bridged.yaml
sudo netplan apply 2>/dev/null

### Remove bridge sysctl config if created
sudo rm -f /etc/sysctl.d/bridge.conf

### Verify bridge interfaces
ip link show type bridge

## Verification

### Docker: should show empty lists
echo "=== Docker ==="
docker ps -a
docker volume ls
docker network ls
docker images

### libvirt: should show no VMs, only default network
echo "=== libvirt VMs ==="
virsh list --all

echo "=== libvirt Networks ==="
virsh net-list --all

echo "=== Storage Pools ==="
virsh pool-list --all

echo "=== Bridge Interfaces ==="
brctl show

echo "=== Disk Images ==="
ls /var/lib/libvirt/images/

### libvirtd should still be running (Module 2 needs it)
echo "=== libvirtd Status ==="
systemctl is-active libvirtd

## Deletion/Verification Screenshots
<img width="772" height="166" alt="Screenshot 2026-09-09 091756" src="https://github.com/user-attachments/assets/322131c5-9b46-4f86-b540-64e1ed92f4df" />
<img width="438" height="75" alt="Screenshot 2026-09-09 095029" src="https://github.com/user-attachments/assets/47aca92c-2e24-4ba4-955c-c5daace10d1c" />


## Student Variable

### Required in every Terraform configuration
variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

## Terraform TVARS
### terraform.tfvars - your personal configuration (not committed to Git)

student_name = "atolbert"   # Your student identifier (lowercase)
web_port     = 8081      # Web server port (coordinate with partner)
host_port    = 8081      # Same as web_port for Docker stack

## Verify before Apply

### Check what already exists on the server
terraform state list

### Preview changes (look for name collisions)
terraform plan

### Check Docker containers (manual inspection)
docker ps -a

### Check libvirt VMs (manual inspection)
virsh list --all

## Terraform Key Commands

### Initialize the working directory (download providers)
terraform init

### Preview changes without applying them
terraform plan

### Apply the changes (creates/modifies/destroys resources)
terraform apply

### Destroy all managed resources
terraform destroy

### Show the current state
terraform show

### List all resources in the state
terraform state list


## Main.tf Configuration
https://github.com/andrewtolbert4/SYS-350/blob/main/main.tf

## Commencing Terraform (Docker)

### Initialize the working directory (downloads the Docker provider)
terraform init

### Preview what Terraform will create (use YOUR student name)
terraform plan -var="student_name=atolbert"

### Create the resources (type "yes" when prompted)
terraform apply -var="student_name=atolbert" -var="host_port=8081"

### Verify the container is running (notice YOUR student name prefix)
docker ps

### Tear down all resources when done
terraform destroy -var="student_name=atolbert"

## Main-Libvirt Configuration
https://github.com/andrewtolbert4/SYS-350/blob/main/libvirt/main-libvirt.tf

## Commencing Terraform (Libvirt)

### Initialize the working directory (downloads the libvirt provider)
terraform init

### Preview what Terraform will create (use YOUR student name)
terraform plan -var="student_name=atolbert"

### Create the resources (type "yes" when prompted)
terraform apply -var="student_name=atolbert"

### Verify the VM is running (notice YOUR student name prefix)
virsh list --all

<img width="468" height="70" alt="Screenshot 2026-09-11 090832" src="https://github.com/user-attachments/assets/0752d023-4ac6-4422-88b8-93c3bb4d883f" />

### Verify the network exists
virsh net-list --all

<img width="464" height="65" alt="Screenshot 2026-09-11 090943" src="https://github.com/user-attachments/assets/5614d626-659b-46c3-aaf1-66ad62a43628" />

### Tear down all resources when done
terraform destroy -var="student_name=atolbert"

<img width="674" height="243" alt="Screenshot 2026-09-11 091249" src="https://github.com/user-attachments/assets/ad82078f-438a-43f0-a02e-51c60a4ab879" />

## Version Control with Git
### Initialize a Git repo for your Terraform project
git init
git add *.tf .gitignore
git commit -m "Initial Terraform configuration"

### After making changes
terraform fmt          # Format the code
terraform validate     # Check for errors
git add *.tf
git commit -m "Add Docker network and volume"

### Push to a remote (VM #3 as your backup)
git remote add origin user@vm3:/srv/git/terraform-infra.git
git push -u origin main

## Terraform Commands for Code Quality

### Format all .tf files consistently
terraform fmt

### Validate configuration syntax
terraform validate

### Show the execution plan (always run before apply)
terraform plan

### Apply with auto-approve (skip confirmation prompt)
terraform apply -auto-approve

### Destroy with auto-approve
terraform destroy -auto-approve

What I enjoyed: I enjoyed the introduction and ease of using Terraform, as I felt it was much easier to create.

What I struggled with: I struggled with downloading Terraform, placing main.tf and main-libvirt.tf in separate directories, and removing the network bridge completely.





