# AWS Load-Balanced Web Application (VPC + ALB)

## 📌 Project Overview
This project demonstrates a **load-balanced and highly available cloud architecture** on AWS.  
The primary goal of this project is to understand **AWS networking, load balancing, target groups, and traffic flow**, rather than application complexity.

A custom VPC was created with public and private subnets. An **Application Load Balancer (ALB)** placed in the public subnet routes incoming traffic to EC2 instances registered in a **Target Group**, based on health checks.

---

## 🏗️ Architecture Overview
- Custom AWS VPC
- Public Subnet
  - Application Load Balancer (ALB)
- Private Subnets
  - EC2 Instances (Backend servers)
- Target Group for routing traffic
- Security Groups for controlled access

The Load Balancer acts as a single entry point and forwards requests only to healthy EC2 instances.

---

## ☁️ AWS Services Used
- Amazon VPC
- Amazon EC2
- Application Load Balancer (ALB)
- Target Groups
- Security Groups
- Elastic IP (used temporarily during networking setup)

---

## 🔀 Traffic Flow
1. User sends an HTTP request to the Load Balancer DNS endpoint.
2. The Application Load Balancer receives the request.
3. ALB checks the Target Group for healthy EC2 instances.
4. Traffic is routed to a healthy instance based on the load-balancing algorithm.
5. The EC2 instance processes the request and returns the response.


---

## 🧪 Application Details
- A simple **Python-based web server** was deployed on EC2.
- The server serves a basic HTML page displaying the instance hostname.
- Health checks were configured to validate instance availability.

This lightweight application was intentionally used to focus on **infrastructure behavior**.

---

## 🔐 Security Configuration
### Load Balancer Security Group
- Inbound: HTTP (Port 80) from `0.0.0.0/0`
- Outbound: Allowed to backend EC2 instances

### EC2 Security Group
- Inbound: Application port traffic allowed **only from ALB security group**
- SSH access restricted to specific IP during setup


---

## 🎯 Use Cases
- Handling increased application traffic
- High availability backend architecture
- Fault-tolerant cloud design
- Learning AWS networking and load balancing fundamentals

---

## 📝 Notes
This project focuses on **cloud architecture and infrastructure concepts** rather than full-stack development.  
It is suitable for **Cloud, DevOps, and Infrastructure-focused roles**.

---

## 👩‍💻 Author
**Ananya Vijay**  
B.Tech CSE | Cloud & DevOps Learner

