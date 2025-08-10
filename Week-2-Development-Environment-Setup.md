# Week 2 – Local Development Setup & Version Control

**Theme:** Developer Basics  
**Goal:** Learn how to set up your coding tools, build and manage code locally, and use version control to track changes.

---

## Welcome to Week 2 at DBZen!

This week, we will set up the tools that most modern developers use every day.  
By the end of the week, you will have a working coding environment and know the basics of Git, the tool for tracking changes in your code.

Don’t worry if this is new — we’ll go step-by-step.

---

## 📅 Weekly Plan

**Each task should take about 1 hour.**  
Focus on making steady progress, not perfection.

---

### **Day 1 – Install VS Code**
- Download and install [Visual Studio Code](https://code.visualstudio.com/), a popular code editor.
- Open it and explore the interface.

---

### **Day 2 – Install Git + Git Bash**
- Download and install [Git](https://git-scm.com/).
- Make sure **Git Bash** is installed (a command-line tool for Git commands).
- Open Git Bash and type:
  ```bash
  git --version

### Day 3 - Install Python or Node.js

1. **Choose Your Language**
   - Decide whether you want to install **Python** or **Node.js** based on your project requirements.

2. **Install Python**
   - Go to the [Python downloads page](https://www.python.org/downloads/).
   - Download the latest version for your operating system.
   - During installation, make sure to check **"Add Python to PATH"**.
   - Verify the installation:
     ```bash
     python --version
     ```

3. **OR Install Node.js**
   - Go to the [Node.js downloads page](https://nodejs.org/en/download/).
   - Download the LTS (Long Term Support) version for your operating system.
   - Verify the installation:
     ```bash
     node --version
     npm --version
     ```

4. **Confirm Installation**
   - Open a terminal or command prompt and run the above commands to ensure your chosen language is properly installed.
## Day 4 - Clone a Public GitHub Repository

1. **Find a Repository**
   - Visit [GitHub.com](https://github.com) and search for a public repository that interests you (e.g., a "Hello World" project or an open-source library).

2. **Copy the Repository URL**
   - On the repo page, click **Code** → copy the HTTPS or SSH URL.

3. **Clone the Repository Using Git Bash**
   ```bash
   git clone [repo-url]
