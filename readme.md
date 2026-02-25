# Node.js Application Deployment using Jenkins Freestyle Jobs

## Project Overview

This project demonstrates end-to-end automation of a Node.js application deployment using Jenkins Freestyle jobs on an Ubuntu EC2 instance.

The deployment pipeline is broken into four independent Jenkins jobs, each responsible for a specific task such as installing Node.js, cloning the repository, installing dependencies, and deploying the application using PM2.

## Project Objectives

- Automate Node.js application deployment using Jenkins

- Learn Jenkins Freestyle job chaining

- Install and manage Node.js runtime on a server

- Deploy and manage Node.js applications using PM2

- Implement a modular CI/CD pipeline

Services & Tools Used

Service / Tool

AWS EC2 (Ubuntu) :
Host Jenkins and Node.js app

Jenkins :
CI/CD automation tool

Jenkins Git Plugin :
Clone source code

Node.js :
Application runtime

npm :
Node package manager

PM2 :
Node.js process manager

GitHub :
Source code repository

Linux (Ubuntu) :
Operating system

## Architecture

![alt text](<WhatsApp Image 2026-02-16 at 5.08.48 PM.jpeg>)

## Project Structure (Jenkins Jobs)
```
01-node-install
        ↓
02-node-clone
        ↓
03-node-dependency-install
        ↓
04-node-deploy
```
Each job triggers the next job using Post Build Actions

### Security Group Configuration

Port 8080 – Jenkins dashboard

Port 3000 – Node.js application access

![alt text](<Screenshot (127).png>)

## Implementation Steps

### Step 1: Create EC2 Instance
Launch Ubuntu EC2 instance

Name the instance: Jenkins

Install Jenkins and start the service

Access Jenkins using:
```
http://<EC2-Public-IP>:8080
```
![alt text](<WhatsApp Image 2026-02-14 at 8.07.13 PM.jpeg>)

### Step 2: Jenkins Job – 01-node-install
Purpose: Install Node.js, npm, and PM2

**Build Steps (Execute Shell):**
```
sudo apt update -y
sudo apt install nodejs -y
sudo apt install npm -y
sudo npm install -g pm2
```
![alt text](<Screenshot (122).png>)

**Post Build Action:**

- Trigger next job:

  02-node-clone

![alt text](<Screenshot (114).png>)

## Step 3: Jenkins Job – 02-node-clone

Purpose: Clone Node.js application repository

Prerequisite:

- Install Git Plugin in Jenkins

**Build Steps:**

- Select Git

- Provide GitHub repository URL
```

```
![alt text](<Screenshot (115).png>)


**Post Build Action:**

- Trigger next job: 

  03-node-dependency-install
  
![alt text](<Screenshot (116).png>)

## Step 4: Jenkins Job – 03-node-dependency-install

Purpose: Install Node.js dependencies

**Build Steps (Execute Shell):**
```
cd /var/lib/jenkins/workspace/02-node-clone
npm install
```
![alt text](<Screenshot (117).png>)

**Post Build Action:**

- Trigger next job: 
 
  04-node-deploy

![alt text](<Screenshot (118).png>)

## Step 5: Jenkins Job – 04-node-deploy

Purpose: Deploy and run Node.js application using PM2

**Build Steps (Execute Shell):**
```
cd /var/lib/jenkins/workspace/02-node-clone
pm2 start app.js --name node-app || pm2 restart node-app
```
![alt text](<Screenshot (120).png>)

Complete Pipeline Flow
```
01-node-install
        ↓
02-node-clone
        ↓
03-node-dependency-install
        ↓
04-node-deploy
```
Each job triggers the next one using Post Build Actions

![alt text](<Screenshot (123).png>)

![alt text](<Screenshot (124).png>)

![alt text](<Screenshot (125).png>)

![alt text](<Screenshot (126).png>)
## Project Outcomes
- Successfully deployed Node.js app using 
Jenkins Freestyle jobs

- Automated installation, cloning, dependency management, and deployment

- Learned Jenkins job chaining and workspace usage

- Managed Node.js application lifecycle using PM2

- Implemented real-world CI/CD workflow

![alt text](<Screenshot (128).png>)
## Conclusion

This project showcases a practical CI/CD pipeline for Node.js deployment using Jenkins Freestyle jobs.
By breaking the deployment into multiple jobs, the pipeline becomes easy to manage, debug, and scale.

Using PM2 ensures application stability, making this approach suitable for real production environments.
This project provides a strong foundation for advancing toward Jenkins Pipelines (Declarative / Scripted) and more complex DevOps automation.