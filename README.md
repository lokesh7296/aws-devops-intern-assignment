# AWS DevOps Intern Assignment

## EC2 Setup
- Launched Ubuntu 22.04 EC2 instance (t3.micro) in Mumbai region
- Created Security Group allowing ports 22 (SSH) and 80 (HTTP)
- Connected using SSH

## Nginx Installation
sudo apt update && sudo apt upgrade -y
sudo apt install nginx -y
sudo systemctl status nginx
sudo systemctl restart nginx

## Website Hosting
- Created custom index.html with Name, College, Branch, Email, Date
- Deployed at /var/www/html/index.html
- Accessible via EC2 Public IP
