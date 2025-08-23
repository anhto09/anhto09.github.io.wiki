# Week 7 – Intro to DevOps

**Theme:** Automation & Pipelines  
**Goal:** Learn to package an app into a container and set up automated workflows. Understand why these tools save time and prevent errors.

---

## Why This Week Matters

- **Deployable data:** Package and deploy your apps quickly and easily.  
- **Smooth to production:** DevOps makes moving from coding to deployment faster and more consistent.  
- **Automate the boring stuff:** Let tools handle repetitive work so you can focus on solving problems.  
- **Containers = consistency:** Run your app the same way everywhere, avoiding “works on my machine” issues.  
- **Pipelines for speed:** Automated testing and deployment make shipping code reliable and fast.

---

## Phase 1 – Preparation & Resourcefulness Challenge (Days 1–2)

- **Improve your Week 6 script:**  
  Add error handling for:  
  - API request failures  
  - JSON parsing errors  
  - File permission or disk space issues  
  - Clear logs and error codes  
  **Goal:** A stronger script that fails gracefully.

- **Manual typing challenge (2 videos):**  
  - *Video 1:* Type your improved script by hand into a plain text editor (10–15 min).  
  - *Video 2:* Without your original file, retype it by watching Video 1 (20–30 min), fixing errors as you go.  
  **Goal:** Build patience, problem-solving, and see why automation matters.

- **Set up a cloud environment with Docker (no local install):**  
  - Best: GitHub Codespaces (ready Linux + Docker)  
  - Alternative: Play with Docker (quick terminal practice)  
  **Goal:** Have a working Docker setup in the cloud.

---

## Phase 2 – Learn Docker Basics (Days 3–4)

- **Docker commands to practice:**  
  `docker version`, `docker info`, `docker pull`, `docker run`, `docker ps`, `docker stop`, `docker rm`, `docker images`, `docker rmi`

- **Run containers:**  
  - nginx web server (check with `curl localhost`)  
  - Postgres database (learn environment variables + ports)  
  - Stop and remove containers when done

- **Containerize your Week 6 app:**  
  - Make a `week7_devops` folder in your repo  
  - Copy your improved script into it  
  - Write a Dockerfile:  
    - Use a base image (e.g., `python:3.9-slim`)  
    - Copy your script in  
    - Install needed packages  
    - Set the run command  
  - Build: `docker build -t my-api-app .`  
  - Run and test your container

---

## Phase 3 – Automate with GitHub Actions (Day 5)

- Learn CI/CD basics – How automated pipelines test and deploy code.

- Create a workflow file `.github/workflows/main.yml` with:  
  - Trigger on pushes to `main` branch  
  - Checkout code  
  - Build your Docker image  
  - Run a simple test inside the container  
  - (Optional) Deploy with a free service like Google Cloud Run

**Goal:** Automatic build/test for your containerized app.

---

## Phase 4 – Document & Share (Days 6–7)

- **Update your repo with:**  
  - Dockerfile  
  - Improved Week 6 script  
  - GitHub Actions workflow file  
  - README explaining:  
    - Week 7 goals and tasks  
    - How to build/run the Docker image  
    - How the workflow works  
    - Your thoughts on the manual typing challenge

- **Write a blog post covering:**  
  - What DevOps, containers, and CI/CD are  
  - How you learned Docker and built your container  
  - Why automation helps  
  - What you learned from the challenge  
  - Problems you solved

- **Record a short video (5–10 min) including:**  
  - Intro to DevOps/Docker/CI-CD  
  - Clips from your two typing videos  
  - Demo Docker commands in Codespaces  
  - Show your image build and run  
  - Show your GitHub Actions workflow running  
  - Share your main takeaways

---

## Tips

- Be patient – Manual typing is tough but worth it.  
- Read error messages – They’re your best debugging clues.  
- Get help for concepts – Look things up, but don’t copy code directly.  
- Commit often – Keep your GitHub repo updated.  
- Ask for help – DevOps can be tricky at first.