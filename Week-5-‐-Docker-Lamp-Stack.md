# Week 5 - Docker Lamp Stack
##Anatomy of the Compose File:
<img width="785" height="420" alt="Screenshot 2026-09-29 at 9 39 21 AM" src="https://github.com/user-attachments/assets/742d9e51-e018-4c3d-88b3-a2a415cca6e7" />

## Running the Stack
###Commands:
# Navigate to the lamp-stack directory
cd /home/cncs-sysadmin/sys-350/web_resources/docker/lamp-stack

### Build and start all containers
docker compose up -d

### Check that both containers are running
docker compose ps

### View logs
docker compose logs -f

### Test the application
curl http://localhost:8080

### Tear down when done
docker compose down
## Screensheets:
<img width="1031" height="450" alt="Screenshot 2026-09-29 at 10 09 40 AM" src="https://github.com/user-attachments/assets/2ec0a79a-82c3-4b4d-986c-26e20f426e13" />
<img width="1148" height="66" alt="Screenshot 2026-09-29 at 10 10 25 AM" src="https://github.com/user-attachments/assets/c4a296e7-2607-4d08-b405-3db5f3694ae1" />
<img width="579" height="36" alt="Screenshot 2026-09-29 at 10 13 05 AM" src="https://github.com/user-attachments/assets/79a4b3ae-4156-4e17-a353-61141d262f2b" />
<img width="556" height="79" alt="Screenshot 2026-09-29 at 10 14 07 AM" src="https://github.com/user-attachments/assets/57a3b2e1-9ccc-4f51-b82e-15cdc930cd52" />

## Docker Terraform Conversion Map
<img width="789" height="433" alt="Screenshot 2026-09-29 at 10 34 04 AM" src="https://github.com/user-attachments/assets/46e9d836-a339-4559-85a4-959793070a3a" />

## Applying Terraform
<img width="1171" height="526" alt="Screenshot 2026-09-29 at 10 35 50 AM" src="https://github.com/user-attachments/assets/462fd4c7-b002-416b-9024-e595fe41b47c" />

##Scale to 10
<img width="1183" height="369" alt="Screenshot 2026-09-29 at 10 47 14 AM" src="https://github.com/user-attachments/assets/7ac65c23-a4c4-4e7d-b4d5-4989a5fb69d0" />

Github Link to Main.tf, Variables.tf, Outputs.tf, Terraform.tfvars, and .gitignore:
https://github.com/andrewtolbert4/SYS-350/tree/main/lamp-stack-terraform