# Week 4 – Cloud Fundamentals (Free Tier Only)

Hello Interns,  

Welcome to Week 4 at DBZen! This week, we're shifting our focus to the foundational concepts of cloud computing. The goal is to understand what cloud is, and how to explore its interfaces and command-line tools without incurring any costs. Don't worry if these platforms seem complex at first — this guide will walk you through each task, one step at a time.

---

## WEEKLY TASK PLAN

### ☁️ Theme: Cloud Awareness (no spend)  
**Goal:** Understand what cloud is, explore UI + CLI.

---

## Week Four Tasks: Daily Breakdown  
Each task should take approximately 1 hour. Pace yourself — your goal is progress, not perfection.

### 1. AWS Cloud Practitioner Essentials (Free Learning Module)  
- Navigate to the AWS Training and Certification website.  
- Find and begin the free **AWS Cloud Practitioner Essentials** course.  
- Focus on understanding core cloud concepts, AWS global infrastructure, and key AWS services.  
- No certification needed this week, just engagement with the content.

---

### 2. Azure Fundamentals (MS Learn - Free Learning Module)  
- Go to Microsoft Learn.  
- Find and start the **Azure Fundamentals** learning path (AZ-900 equivalent content).  
- Explore modules on cloud concepts, Azure architecture and services.

---

### 3. Google Cloud Skills Boost Intro Module (Free Learning Module)  
- Access Google Cloud Skills Boost (formerly Qwiklabs).  
- Enroll in an introductory-level learning path or module that covers basic Google Cloud Platform concepts and services.  
- Aim for an introductory quest that uses free credits or doesn't incur costs.

---

### 4. CLI Installation (AWS CLI, Azure CLI, gcloud SDK)  
- Install the AWS Command Line Interface (CLI) on your local machine.  
- Install the Azure Command-Line Interface (CLI) on your local machine.  
- Install the Google Cloud SDK (which includes the gcloud CLI) on your local machine.  
- Verify each installation by running a simple version command:  
  ```bash
  aws --version
  az --version
  gcloud --version

### 5. Explore "Dry-Run" Deployments (No Billable Services)

Using the newly installed CLIs, try commands that simulate operations without creating billable resources:

#### AWS:
- Example:  
  ```bash
  aws s3api list-bucket

 #### Azure: 
- Try commands like:

```bash
Copy
Edit
az group list
az account show
az group create --name myResourceGroup --location eastus --no-wait --debug
(Debug shows API calls but does not create resources unless confirmed.)

GCP:

