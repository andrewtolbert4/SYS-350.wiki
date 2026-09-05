# Week 2 - KVM and Docker Setup

Checking to see if KVM modules are loaded and checking processor virtualization support:
<img width="546" height="96" alt="Screenshot 2026-09-05 at 9 49 49 AM" src="https://github.com/user-attachments/assets/fe3ba595-ec91-4abb-a61c-4f5406fea0b6" />
<img width="663" height="568" alt="Screenshot 2026-09-05 at 9 50 39 AM" src="https://github.com/user-attachments/assets/b1b1c694-7b4a-47e9-ae45-f56e289916bd" />
Checking the virtualization support in CPU flags:
<img width="456" height="34" alt="Screenshot 2026-09-05 at 9 52 21 AM" src="https://github.com/user-attachments/assets/9d6d21f1-0206-431f-9c50-f089f877e212" />
## Instructions for Installing Ubuntu Server
### Update package index and install KVM packages
sudo apt update
sudo apt install -y qemu-system-x86 libvirt-daemon-system libvirt-clients \bridge-utils virtinst virt-manager cockpit cockpit-machines
### Add your user to the libvirt group
sudo usermod -aG libvirt $USER
sudo usermod -aG kvm $USER
### Start and enable the libvirtd service
sudo systemctl enable --now libvirtd
### Verify installation
virsh list --all

<img width="345" height="85" alt="Screenshot 2026-09-05 at 9 55 53 AM" src="https://github.com/user-attachments/assets/ef57aaa5-37a0-4d31-8068-1fe5025d75da" />

### Verification Commands:
<img width="407" height="111" alt="Screenshot 2026-09-05 at 9 58 17 AM" src="https://github.com/user-attachments/assets/2487a1e1-f189-41ac-9f0c-ce7ae77307ca" />
<img width="648" height="646" alt="Screenshot 2026-09-05 at 9 58 40 AM" src="https://github.com/user-attachments/assets/b8b7a935-3671-4a02-879a-22c692871d44" />

## VM Lifecycle Commands:

### List all VMs (running and stopped)
virsh list --all
Id Name State
------------------------------
1 ubuntu-server running
2 win-server shut off
### Start a VM
virsh start ubuntu-server
### Graceful shutdown (sends ACPI signal, waits for guest OS to shut down)
virsh shutdown ubuntu-server
### Force stop (equivalent to pulling the power cord)
virsh destroy ubuntu-server
### Suspend (pause, state saved to memory)
virsh suspend ubuntu-server
### Resume from suspend
virsh resume ubuntu-server

## Instructions for Creating Linux VM
#### Download Ubuntu Server 22.04 ISO
wget -P /var/lib/libvirt/images/ \
https: /releases.ubuntu.com/22.04/ubuntu-22.04.5-live-server-amd64.iso
### Create Ubuntu VM
virt-install \
    --name ubuntu-server \
    --ram 4096 \
    --vcpus 4 \
    --disk path=/var/lib/libvirt/images/ubuntu- server.qcow2,size=40,format=qcow2 \
    --cdrom /var/lib/libvirt/images/ubuntu-22.04.5-live-server-amd64.iso \
    --os-variant ubuntu22.04 \
    --network bridge=virbr0 \
    --graphics vnc,listen=127.0.0.1,port=-1 \
    --boot uefi

## Creating a Windows Server VM
### Create Windows Server 2022 VM
virt-install \
    --name win-server \
    --ram 8192 \
    --vcpus 4 \
    --disk path=/var/lib/libvirt/images/win-server.qcow2,size=80,format=qcow2 \
    --cdrom /var/lib/libvirt/images/WindowsServer2022.iso \
    --disk path=/var/lib/libvirt/virtio-win.iso,device=cdrom,bus=sata \
    --os-variant win2022 \
    --network bridge=virbr0,model=virtio \
    --graphics vnc,listen=0.0.0.0,port=-1 \
    --boot uefi

## Taking a Snapshot
### Before taking a snapshot, ensure the VM is shutdown

### Create a snapshot of a running VM's disk
virsh snapshot-create-as -domain ubuntu-server \
    --name "pre-upgrade" \
    --description "Snapshot before system upgrade"
### List snapshots for a VM
virsh snapshot-list ubuntu-server
### Revert to a snapshot
virsh snapshot-revert ubuntu-server -snapshotname "pre-upgrade"
### Delete a snapshot
virsh snapshot-delete ubuntu-server -snapshotname "pre-upgrade"

## Essential Docker Commands:

### Install Docker
sudo apt install docker.io docker-compose-v2
### Pull an image from a registry
docker pull nginx:latest
### Run a container (detached, with port mapping)
docker run -d \
    --name web-server \
    -p 8080:80 \
    -v /data/nginx/html:/usr/share/nginx/html:ro \
nginx:latest
### List running containers
docker ps
### List all containers (including stopped)
docker ps -a
### View container logs
docker logs -f web-server
### Execute a command in a running container
docker exec -it web-server /bin/bash
### Stop and remove a container
docker stop web-server
docker rm web-server
### Remove an image
docker rmi nginx:latest


## Create the Docker Compose:
<img width="650" height="613" alt="Screenshot 2026-09-05 at 10 07 34 AM" src="https://github.com/user-attachments/assets/9a9b68b5-7ce6-4410-82e6-ff034f2d99c1" />
<img width="554" height="166" alt="Screenshot 2026-09-05 at 10 13 50 AM" src="https://github.com/user-attachments/assets/459d9d49-91b9-423e-ba6e-f66222a91e85" />

## Docker Compose Commands:

### Start all services defined in docker-compose.yml
docker compose up -d
### View running services
docker compose ps
### View logs for all services
docker compose logs -f
### Stop and remove all services
docker compose down
### Stop and remove including volumes
docker compose down -v

## Backups

### Export VM definition (always back up the XML)
virsh dumpxml myvm > backups/myvm.xml
### Create a consistent disk backup using virsh snapshot
virsh snapshot-create-as -domain myvm \
    --name "backup-$(date +%Y%m%d)" \
    --disk-only \
    --atomic
### Copy the disk image (snapshot overlay is now consistent)
cp /var/lib/libvirt/images/myvm.qcow2 backups/
### Remove the snapshot overlay after backup completes
virsh snapshot-delete myvm -snapshotname "backup-$(date +%Y%m%d)"
### Alternative: offline backup (stop VM, copy disk, start VM)
virsh shutdown myvm
cp /var/lib/libvirt/images/myvm.qcow2 backups/myvm-$(date +%Y%m%d).qcow2
virsh start myvm
### Export container configuration
docker inspect mycontainer > backups/mycontainer-config.json
### Save a container image to a tar file
docker save myimage:latest | gzip > backups/myimage-latest.tar.gz
### Backup named volumes
docker run -rm \
    -v myvolume:/data:ro \
    -v $(pwd)/backups:/backup \
    alpine tar czf /backup/myvolume-backup.tar.gz -C /data .
#### Restore a saved image
docker load < backups/myimage-latest.tar.gz
### Restore a volume from backup
docker run -rm \
    -v myvolume:/data \
    -v $(pwd)/backups:/backup \
    alpine tar xzf /backup/myvolume-backup.tar.gz -C /data



## 1. What did you like the most about this exercise?
I enjoyed our first dive into Docker and the more laid-back lab style. Very well guided.
## 2. 1. What did you like the least about this exercise?
Had some issues with the docker-compose final, but was able to figure it out.