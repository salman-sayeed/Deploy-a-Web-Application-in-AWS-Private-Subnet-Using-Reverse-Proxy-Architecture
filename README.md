# Deploy a Web Application in a Private Subnet Using Reverse Proxy Architecture
**Date:** 17th July, 2026

---

## Objective

Build a secure two-tier network architecture on AWS using a Virtual Private Cloud (VPC) to isolate backend resources while maintaining controlled public access.

---

## 1. Networking

### 1.1 Create a VPC

<img src="./screenshots/1.png" width="500" alt="VPC Creation" />

*Image 1: VPC Creation*

### 1.2 Create Two Subnets (Public & Private)

<img src="./screenshots/2.png"  width="500" alt="Public and Private Subnet Creation" />

*Image 2: Public & Private Subnet Creation*

### 1.3 Create and Configure Network Components

#### Internet Gateway

<img src="./screenshots/3-1.png"  width="500" alt="Internet Gateway Creation" />

*Image 3: Internet Gateway Creation*

#### NAT Gateway

<img src="./screenshots/3-2.png"  width="500" alt="NAT Gateway Creation" />

*Image 4: NAT Gateway Creation*

#### Public Route Table

<img src="./screenshots/3-3.png" width="500" alt="Public Route Table Creation" />

*Image 5: Public Route Table Creation*

#### Private Route Table

<img src="./screenshots/3-4.png" width="500" alt="Private Route Table Creation" />

*Image 6: Private Route Table Creation*

### 1.4 Associate Route Tables with Subnets

<img src="./screenshots/3-5.png"  width="500" alt="Associate route tables with their respective subnets" />

*Image 7: Associate route tables with their respective subnets*

---

## 2. EC2 Deployment

### 2.1 Public Subnet

#### EC2 Creation

<img src="./screenshots/4-1.png"  width="500" alt="Public EC2 Creation" />

*Image 8: Public EC2 Creation*

#### Nginx Installed

<img src="./screenshots/4-2.png"  width="500" alt="Nginx Installed" />

*Image 9: Nginx Installed*

#### Nginx Reverse Proxy Verification

<img src="./screenshots/4-3.png"  width="500" alt="Reverse Proxy Verification" />

*Image 10: Reverse Proxy Verification*

### 2.2 Private Subnet

#### EC2 Creation

<img src="./screenshots/4-4.png"  width="500" alt="Private EC2 Creation" />

*Image 11: Private EC2 Creation*

---
