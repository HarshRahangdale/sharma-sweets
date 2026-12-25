# Sharma Sweets: CI/CD with Jenkins on Azure

A push to GitHub automatically updates the website.

## Flow
GitHub -> Jenkins (Poll SCM, about every 2 min) -> Nginx on an Azure VM

## Tools
Azure VM (Ubuntu 24.04), NSG, Jenkins, Git/GitHub, Nginx

## Pipeline
1. Check: fails if index.html is missing or empty
2. Deploy: copies index.html to /var/www/html

## Setup
1. Create the VM; open ports 22 and 8080 to my IP, and 80 to all
2. Install Java 21, Nginx and Jenkins
3. Give the jenkins user ownership of /var/www/html
4. Create a Pipeline job from this repo and enable Poll SCM

## Possible improvements
GitHub webhook, HTTPS, separate web server, HTML validation
