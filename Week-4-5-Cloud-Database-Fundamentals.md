## Welcome Interns!

Welcome to Week 4 at DBZen! This week, we shift focus to foundational cloud computing concepts. The goal is to understand what cloud computing is and explore both user interfaces (UI) and command-line tools (CLI) without incurring any costs. Don’t worry if these platforms seem complex at first — this guide will walk you through each task step-by-step.

---

## Theme  
**Cloud Awareness (no spend)**

## Goal  
Understand cloud fundamentals and explore UI + CLI tools.

---

## Weekly Task Plan: Daily Breakdown

Each task should take approximately **1 hour**. Pace yourself — your goal is progress, not perfection.

### 1. AWS Cloud Practitioner Essentials (Free Learning Module)
- Visit the [AWS Training and Certification](https://aws.amazon.com/training/) website.
- Find and start the free **AWS Cloud Practitioner Essentials** course.
- Focus on:  
  - Core cloud concepts  
  - AWS global infrastructure  
  - Key AWS services  
- No certification needed this week; just engage with the content.

### 2. Azure Fundamentals (Microsoft Learn - Free Learning Module)
- Go to [Microsoft Learn](https://learn.microsoft.com/en-us/training/).
- Find and start the **Azure Fundamentals** learning path (AZ-900 equivalent content).
- Explore modules on cloud concepts, Azure architecture, and services.

### 3. Google Cloud Skills Boost Intro Module (Free Learning Module)
- Access [Google Cloud Skills Boost](https://www.cloudskillsboost.google/).
- Enroll in an introductory learning path or module covering basic Google Cloud Platform (GCP) concepts.
- Choose quests that use free credits or incur no costs.

### 4. CLI Installation (AWS CLI, Azure CLI, gcloud SDK)
- Install the following command-line tools on your local machine:  
  - [AWS CLI](https://aws.amazon.com/cli/)  
  - [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)  
  - [Google Cloud SDK (gcloud CLI)](https://cloud.google.com/sdk/docs/install)  
- Verify installation by running these commands in your terminal:  
  ```bash
  aws --version
  az --version
  gcloud --version
5. Explore "Dry-Run" Deployments (No Billable Services)
Using the installed CLIs, try commands that simulate or query resources without deploying billable services:

AWS

bash
Copy
Edit
aws s3api list-buckets
aws ec2 describe-regions
(Note: --dry-run is not universally supported.)

Azure

bash
Copy
Edit
az group list
az account show
az group create --name myResourceGroup --location eastus --no-wait --debug
GCP

bash
Copy
Edit
gcloud compute instances create --dry-run
Goal: Get comfortable with CLI syntax and interacting with cloud services without spending money.

Communication & Reflection
LinkedIn Blog Post
Title: "Week 3: Diving into Programming & the Command Line - My Developer Mindset Journey"

Content:

Reflect on learning Python basics and CLI usage.

Discuss how the command line enhances development workflows.

Share insights from writing CLI scripts (problem-solving, error handling).

Introduce your small project ("To-Do CLI App" or "File Sorter") and initial progress.

Discuss Git and GitHub version control from Week 3.

Highlight one "developer mindset" principle that resonated with you this week.

Length: 300-500 words

Deliverable: Draft blog post (Google Doc, Markdown, etc.)

YouTube Recap Video
Content:

Brief introduction and recap of Week 3’s theme.

Demo running a basic CLI script (e.g., calculator) from terminal.

Walkthrough initial functionality of your small project.

Showcase your GitHub repo for Week 3.

Share your biggest learnings and challenges.

Connect activities to the "Developer Mindset" theme.

Duration: 3-5 minutes

Deliverable: Link to uploaded video (unlisted YouTube, Google Drive, etc.)