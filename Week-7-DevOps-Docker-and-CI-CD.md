# Week 7: Intro to DevOps

---

## Welcome Interns!

Welcome to Week 7 at DBZEN! This week will be intense and incredibly valuable as we build on your API skills by diving into DevOps concepts — focusing on automation, containerization, and continuous delivery. You will develop automation muscle and gain a practical understanding of modern software deployment.

---

## Theme  
**Automation & Pipelines**

## Goal  
Build automation skills by containerizing an application and creating automated workflows, while tackling unique challenges to highlight the value of these practices.

---

## DBZEN Intro: The Engine of Efficiency

- **Deployable Data:** Package and deploy your data-handling applications efficiently.  
- **Build Bridges to Production:** DevOps creates seamless transitions from development to deployment for speed and consistency.  
- **Zenith of Automation:** Master tools that automate repetitive tasks, freeing you to innovate.  
- **Empowerment Through Containers:** Containers ensure consistent environments, solving "works on my machine" problems.  
- **Navigating CI/CD:** Understand how automated pipelines test and deploy code reliably and faster.

---

## Weekly Task Plan

### Phase 1: Pre-flight Checks & The Resourcefulness Challenge (Days 1-2)

#### 1. Exceptional Handling Audit & Implementation (Week 6 Script Review)  
- Review your Week 6 API + CSV script.  
- Identify failure points and add robust error handling:  
  - API request failures (timeouts, HTTP errors).  
  - JSON parsing errors.  
  - File operation issues (permissions, disk space).  
  - Graceful exits with error codes and clear logging.  
- **Goal:** Resilient script with clear error feedback.

#### 2. The Monotony & Resourcefulness Challenge (Two-Video Task)  
- **Video 1:** Record yourself hand-typing your error-handled Week 6 script into a plain text editor (10-15 mins). Upload privately.  
- **Video 2:** Without referencing your original file or copy/pasting, re-type the script by watching Video 1 (20-30+ mins). Use error messages and general knowledge to debug. Upload.  
- **Goal:** Develop patience, resourcefulness, and understand why automation matters.

#### 3. Cloud Environment Setup (No Local Docker Installation)  
- **Option 1 (Recommended):** Use [GitHub Codespaces](https://github.com/features/codespaces) — launch a Codespace for a ready Linux environment with Docker.  
- **Option 2:** Use [Play with Docker (PWD)](https://labs.play-with-docker.com/) for quick terminal practice if Codespaces is not accessible.  
- **Goal:** Set up a cloud environment with Docker.

---

### Phase 2: Docker Fundamentals (Days 3-4)

#### 4. Docker Basics & Commands  
- Run commands like `docker version`, `docker info`.  
- Practice `docker pull`, `docker run`, `docker ps`, `docker stop`, `docker rm`, `docker images`, `docker rmi`.  
- **Goal:** Gain familiarity with Docker CLI basics.

#### 5. Pull and Run Containers  
- Pull and run an `nginx` web server container; verify with `curl localhost`.  
- Pull and run a `postgres` database container; learn environment variables and port mapping.  
- Practice stopping and removing containers.  
- **Goal:** Manage standard Docker images.

#### 6. Containerize Your Week 6 App  
- Create a `week7_devops` folder in your repo/Codespace.  
- Copy your error-handled Week 6 script there.  
- Create a `Dockerfile` that:  
  - Uses a base image (e.g., `python:3.9-slim`, `node:16-alpine`).  
  - Copies your script into the container.  
  - Installs dependencies (e.g., `requests`).  
  - Specifies the command to run your script.  
- Build your image:  
  ```bash
  docker build -t my-api-app .
Run the container and verify it executes correctly (consider mounting volumes to view output files).

Goal: Functional Dockerfile and runnable image.

Phase 3: Automation with GitHub Actions (Day 5)
7. Introduction to CI/CD & GitHub Actions
Read about Continuous Integration (CI) and Continuous Deployment (CD).

Learn basics of GitHub Actions.

Goal: Conceptual understanding of automated pipelines.

8. Create a GitHub Actions Workflow
Create .github/workflows/main.yml in your repo.

Define workflow triggered on pushes to main.

Steps should:

Checkout code.

Build your Docker image (use docker/build-push-action or similar).

Run a simple test inside the container (e.g., execute script, verify CSV creation).

(Optional) Deploy using free services like Google Cloud Run if comfortable.

Commit and push workflow to trigger the action.

Goal: Automated build/test workflow for your containerized app.

Phase 4: Documentation & Sharing (Days 6-7)
9. Update GitHub Repository
In week7_devops folder, include:

Dockerfile

Error-handled Week 6 script

GitHub Actions workflow YAML file

Updated README.md explaining:

Week 7 goals and tasks

How to build/run Docker image

How GitHub Actions workflow works

Reflection on the manual typing challenge and automation value

Goal: Well-documented repo showing DevOps progress.

10. Blog Post Recap
Write a blog post covering:

Intro to DevOps, containers, and CI/CD.

Your Docker learning and app containerization journey.

GitHub Actions and automation benefits.

Reflection on the Monotony & Resourcefulness Challenge.

Challenges and solutions.

Goal: Clear, reflective blog post demonstrating your understanding.

11. Video Recap
Create a 5-10 minute video including:

Intro to DevOps, Docker, and CI/CD.

Snippets of your two manual typing videos.

Demo Docker commands in Codespace terminal.

Build and run your Docker image.

Show GitHub Actions workflow running.

Explain flow: code → container → automated pipeline.

Share key takeaways on error handling and automation lessons.

Goal: Engaging video showcasing your hands-on DevOps work.

Important Notes for the Week
Patience is Key: Manual typing is hard but a valuable learning tool.

Embrace Error Messages: They guide you in debugging without direct code access.

Use Conceptual Help: For manual typing, use AI or search engines to understand syntax/errors — avoid direct code copying.

GitHub is Your Hub: Commit frequently, keep your repo updated.

Ask Questions: Reach out whenever stuck; DevOps and CI/CD can be complex.