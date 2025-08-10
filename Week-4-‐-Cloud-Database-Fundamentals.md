# Week 4 – Cloud Fundamentals (Free Tier Only)

Welcome to Week 4 at DBZen!  
This week, we’ll focus on the basics of cloud computing — what it is, how it works, and how to explore it without spending any money. You’ll learn to use both the web (UI) and the command line (CLI) to work with cloud platforms. Don’t worry if it feels new or complicated — we’ll go step-by-step.

---

## Theme  
☁ **Cloud Awareness – Learn the cloud without spending.**

## Goal  
Understand what the cloud is, and explore it using both visual tools and command-line tools.

---

## Daily Plan (about 1 hour per task)

### 1. Learn AWS Basics (Free Course)  
- Go to the AWS Training & Certification site.  
- Start the free **AWS Cloud Practitioner Essentials** course.  
- Focus on key cloud ideas, AWS global setup, and main AWS services.  
- No need to get certified this week — just learn the basics.

---

### 2. Learn Azure Basics (Free Course)  
- Go to Microsoft Learn.  
- Start the **Azure Fundamentals** learning path (AZ-900 content).  
- Learn about cloud concepts, Azure’s structure, and main services.

---

### 3. Learn Google Cloud Basics (Free Course)  
- Go to Google Cloud Skills Boost (Qwiklabs).  
- Take an intro module or quest on Google Cloud concepts and services.  
- Use free credits or free modules so there’s no cost.

---

### 4. Install Cloud CLIs (Command-Line Interfaces)  
- Install these tools on your computer:  
  - AWS CLI  
  - Azure CLI  
  - Google Cloud SDK (includes `gcloud`)  
- Check they’re installed by running:  
  ```bash
  aws --version
  az --version
  gcloud --version
5. Try “Dry-Run” or Safe Commands (No Charges)
Use the CLIs to run safe commands that don’t cost money:

AWS:

bash
Copy
Edit
aws ec2 describe-regions
(or list buckets if supported)

Azure:

bash
Copy
Edit
az group list
az account show
GCP:

bash
Copy
Edit
gcloud compute instances create --dry-run
Focus on learning the command style and reading the results.

Communication & Reflection
🔁 LinkedIn Blog Post
Title: “Week 3: Diving into Programming & the Command Line – My Developer Mindset Journey”

Write about:

Learning Python basics and CLI skills

Why the command line is useful for developers

What you learned from making simple CLI scripts (like handling errors)

Briefly introduce your small project (To-Do CLI App or File Sorter)

How you used Git & GitHub in Week 3

One “developer mindset” principle that stood out to you

Length: 300–500 words
Deliverable: Blog draft

📹 YouTube Recap Video (3–5 min)
Show:

Quick intro + Week 3 theme

Running one CLI script from the terminal

The start of your small project in action

Your GitHub repo for Week 3

Your biggest learning and challenges

How it connects to the “Developer Mindset” idea

Deliverable: Link to your uploaded video

csharp
Copy
Edit

You can paste this directly into your GitHub Wiki page. Need help with other weeks?







You said:
turn this into wiki github format "
Hello Interns,

Welcome to Week 4 at DBZen! This week, we're shifting our focus to the foundational concepts of cloud computing. The goal is to understand what cloud is, and how to explore its interfaces and command-line tools without incurring any costs. Don't worry if these platforms seem complex at first — this guide will walk you through each task, one step at a time.

📅 WEEKLY TASK PLAN

☁️ Week 4: Cloud Fundamentals (Free Tier Only)

Theme: Cloud Awareness (no spend)

Goal: Understand what cloud is, explore UI + CLI

Week Four Tasks: Daily Breakdown

Each task should take approximately 1 hour. Pace yourself — your goal is progress, not perfection.

AWS Cloud Practitioner Essentials (Free Learning Module):

Navigate to the AWS Training and Certification website.

Find and begin the free "AWS Cloud Practitioner Essentials" course.

Focus on understanding core cloud concepts, AWS global infrastructure, and key AWS services.

No certification needed this week, just engagement with the content.

Azure Fundamentals (MS Learn - Free Learning Module):

Go to Microsoft Learn.

Find and start the "Azure Fundamentals" learning path (AZ-900 equivalent content).

Explore modules on cloud concepts, Azure architecture and services.

Google Cloud Skills Boost Intro Module (Free Learning Module):

Access Google Cloud Skills Boost (formerly Qwiklabs).

Enroll in an introductory-level learning path or module that covers basic Google Cloud Platform concepts and services.

Aim for an introductory quest that uses free credits or doesn't incur costs.

CLI Installation (AWS CLI, Azure CLI, gcloud SDK):

Install the AWS Command Line Interface (CLI) on your local machine.

Install the Azure Command-Line Interface (CLI) on your local machine.

Install the Google Cloud SDK (which includes the gcloud CLI) on your local machine.

Verify each installation by running a simple version command (e.g., aws --version, az --version, gcloud --version).

Explore "Dry-Run" Deployments (No Billable Services):

Using the newly installed CLIs (AWS CLI, Azure CLI, gcloud SDK), explore commands that allow for "dry-run" or "simulate" operations without actually deploying billable services.

Examples:

AWS: Use aws s3api list-buckets --dry-run (Note: --dry-run is not universally supported; focus on commands that query existing free resources or have explicit dry-run options, or just simple info queries like aws ec2 describe-regions).

Azure: Explore az group create --name myResourceGroup --location eastus --no-wait --debug(debug often shows API calls, no actual creation unless confirmed). Focus on az group list, az account show, or help commands.

GCP: Use gcloud compute instances create --dry-run (this flag simulates the command).

The goal is to get comfortable with the command syntax and understand how to interact with cloud services via the command line, without spending any money.

Communication & Reflection:
🔁 LinkedIn Blog Post:

Title: "Week 3: Diving into Programming & the Command Line - My Developer Mindset Journey"

Content: Reflect on the experience of learning Python basics and command-line interfaces. Discuss the importance of the command line and how it enhances development workflow. Share insights gained from writing basic CLI scripts (e.g., problem-solving, error handling). Briefly introduce the chosen small project ("To-Do CLI App" or "File Sorter") and the initial steps taken. Discuss the process of using Git and GitHub for version control from Week 3's context. What's one "developer mindset" principle that resonated with them this week?

Length: 300-500 words.

Deliverable: Draft of the blog post.

📹 YouTube Recap Video:

Content: Briefly introduce themselves and the previous week's theme. Demonstrate: Running one of the basic CLI scripts (e.g., the calculator) from the terminal. A quick walk-through of the initial functionality of their chosen small project (To-Do CLI App or File Sorter). Showcase their GitHub repository for Week 3. Share their biggest learning from Week 3 and any challenges encountered. Connect the Week 3 activities to the "Developer Mindset" theme.

Duration: 3-5 minutes.

Deliverable: Link to the uploaded video.


ChatGPT said:
Here’s your Week 4 content formatted for a GitHub Wiki page in markdown:

markdown
Copy
Edit
# Week 4 – Cloud Fundamentals (Free Tier Only)

Hello Interns,  

Welcome to Week 4 at DBZen! This week, we're shifting our focus to the foundational concepts of cloud computing. The goal is to understand what cloud is, and how to explore its interfaces and command-line tools without incurring any costs. Don't worry if these platforms seem complex at first — this guide will walk you through each task, one step at a time.

---

## 📅 WEEKLY TASK PLAN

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
5. Explore "Dry-Run" Deployments (No Billable Services)
Using the newly installed CLIs, try commands that simulate operations without creating billable resources:

AWS:

Example: aws s3api list-buckets (Note: --dry-run is not always supported)

Or use: aws ec2 describe-regions

Azure:

Try commands like:

bash
Copy
Edit
az group list
az account show
az group create --name myResourceGroup --location eastus --no-wait --debug
(Debug shows API calls but does not create resources unless confirmed.)

GCP:

Example:

bash
Copy
Edit
gcloud compute instances create --dry-run
Goal: Get comfortable with command syntax and understand how to interact with cloud services via CLI without spending money.

Communication & Reflection
🔁 LinkedIn Blog Post
Title: "Week 3: Diving into Programming & the Command Line - My Developer Mindset Journey"

Write about:

Learning Python basics and command-line interfaces.

Why the command line is useful for developers.

Insights gained from writing basic CLI scripts (problem-solving, error handling).

Brief introduction to your small project (To-Do CLI App or File Sorter).

How you used Git and GitHub for version control.

One “developer mindset” principle that resonated with you this week.

Length: 300-500 words
Deliverable: Draft of the blog post.

📹 YouTube Recap Video
Create a 3-5 minute video showing:

Brief intro and Week 3 theme.

Running one of your basic CLI scripts (e.g., calculator) from the terminal.

Walk-through of your small project’s initial functionality.

Showcase your GitHub repo for Week 3.

Share your biggest learning and challenges.

Connect Week 3 activities to the “Developer Mindset” theme.

Deliverable: Link to the uploaded video.

vbnet
Copy
Edit
