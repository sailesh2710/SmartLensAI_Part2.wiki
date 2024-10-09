# EC2 Website Deployment Guide

## Overview
The frontend is developed using HTML, CSS, JavaScript, and Bootstrap. Docker is used to containerize the application, and the project is hosted on an EC2 instance.

## Video Tutorial
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/_1cygE1WyyI/0.jpg)](https://www.youtube.com/watch?v=_1cygE1WyyI)


## Table of Contents
- [Source Code](#source-code)
- [Docker Commands](#docker-commands)
- [EC2 Setup](#ec2-setup)
- [Accessing the Hosted Website](#accessing-the-hosted-website)
- [Special Issue 1](#special-issue-1)
- [Special Issue 2](#special-issue-2)

---

## Source Code

### **Part 1: Static Website**
The frontend is built using HTML, CSS, JavaScript, and Bootstrap. It includes the following key pages:
- Home Page
- Contact Page
- About Page
- Pricing Page
### Screenshot of Code:
<img width="800" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/9f9a140c-68f7-499d-9d20-3534c00327ea">

---

## Docker Commands
Steps to Set Up and Run the Application

1. **Build Docker Image:**

   ```bash
   docker build -t nithish742/smartlensai:1.0 

2. **Create a Remote DockerHub Repository:**

   ```bash
   docker create repo nithish742/smartlensai 

4. **Push Docker Image to DockerHub:**
   ```bash
   docker push nithish742/smartlensai:1.0

5. **Pull Docker Image:**

   ```bash
   docker pull nithish742/smartlensai:1.0

6. **Run Docker Container:**
   ```bash
   docker run -d -p 3000:3000 nithish742/smartlensai:1.0

### Screenshots:
- **Docker Hub Commands**  
<img width="700" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/0a541ecb-dd3f-43ad-8a1f-346ac7088377">

- **Docker Hub Repositories**  
<img width="700" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/db3e616e-b27e-46db-9677-4c8ee7208b6b">


- **Docker Hub Tag Information**  
<img width="700" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/186aa068-c0e0-4dc8-b5f1-331a5c797d16">



  
---

## EC2 Setup
Follow these steps to set up and configure your EC2 instance for running Docker containers:

1. **Update EC2 instance:**

   ```bash
   sudo apt update 

2. **Install Docker:**

   ```bash
   sudo apt install docker.io

4. **Check Docker service status:**
   ```bash
   sudo service docker status

5. **List running Docker containers and images:**

   ```bash
   sudo docker ps
   sudo docker images

6. **Run Docker Container:**
   ```bash
   sudo docker run -p 3000:3000 nithish742/smartlensai:1.0

### EC2 Screenshots:
- **EC2 Properties Page**  
<img width="700" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/052782ef-f0b3-46a7-94f0-9affdbc59b77">

- **EC2 Security Page**  
<img width="700" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/57645fa7-7ecf-4dff-a5a3-fa9c2fdc741f">

- **EC2 Terminal**  
<img width="500" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/user-attachments/assets/b5a3c020-7159-4fd6-93ed-a11f7305eb8f">
<img width="600" alt="Screenshot 2024-10-08 at 8 58 59 AM" src="https://github.com/user-attachments/assets/1b1d3c3a-7dab-44d5-8d93-1d0f4835e8a9">



---

## Accessing the Hosted Website
After enabling static website hosting, AWS will provide an **Endpoint URL** under the **Static Website Hosting** section in the **Properties** tab. This URL is where your static website will be accessible.
- **Website hosted on EC2**  

<img width="1000" alt="Screenshot 2024-10-08 at 9 00 51 AM" src="https://github.com/user-attachments/assets/ee711380-5fdf-4483-b1c8-6dc98e5c1823">


- **About Page**  
<img width="800" alt="Screenshot 2024-10-08 at 9 00 51 AM" src="https://github.com/user-attachments/assets/74ec8d74-d054-4b5c-a44e-320e87e6c9fe">

---

## **Special Issue 1**

[Special Issue 1.pdf](https://github.com/user-attachments/files/17301032/Special.Issue.1.pdf)

---

## **Special Issue 2**

[Special Issue 2.pdf](https://github.com/user-attachments/files/17301034/Special.Issue.2.pdf)

---






