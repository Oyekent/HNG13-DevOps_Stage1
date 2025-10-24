# Automated Deployment Script (`deploy.sh`)  
**Author:** Oyemike Chukuneku

This Bash deployment script automates the process of deploying a Dockerized application to a remote Linux server. It handles cloning a Git repository using a Personal Access Token (PAT), setting up Docker, Docker Compose, and Nginx on the remote server, securely transferring project files, deploying containers, and configuring Nginx as a reverse proxy.  

## Features  
- Automated installation of Docker, Docker Compose, and Nginx on the remote host  
- Smart detection of `docker-compose.yml` or `Dockerfile` for deployment  
- SSH connectivity and secure `rsync` file transfer  
- Configurable container internal port  
- Centralized logging and detailed error handling  
- One-command, end-to-end automated deployment
