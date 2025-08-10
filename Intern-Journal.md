# # 
**Week 1-2: Document Local Development Setup**
This guide will help you set up a development environment on a new computer. It includes the tools I used and how to install them. 
**1. VS Code (Visual Studio Code)**
* What is it?
> VS Code is a free code editor made by Microsoft. You use it to write and edit code.
* Why do I use it?
> It supports many programming languages (like Python, JavaScript)
> It has extensions (like Git, Docker, Python support)
> It's lightweight and easy to use
* How to install it:
    1. Go to: https://code.visualstudio.com/
    2. Click Download for your OS (Windows, Mac, Linux)
    3. Open the download file and follow the steps to install
    4. Open VS Code after installation
    5. Install useful extensions:
        * Python
        * Docker
**2. What is Git?**
> Git is a version control system. It helps you track changes in your code and work with GitHub
* Why do I use it?
 > To save code history
 > To work with GitHub (push/pull code)
 > To collaborate with others
* How to install it:
    1. Go to: https://git-scm.com/
    2. Click Download for your OS
    3. Open the installer and click Next (default options are OK)
    4. After installing, open a terminal or command prompt
    5. Type: git --version to check if it works
    6. Set your name and email (only the first time):
        git config --global user.name "Your Name"
        git config --global user.email "your@email.com"

**3. What is Python?**
> Python is a programing language. You use it to build scripts, apps, and automation.
* Why do I use it?
> Easy to learn
> Use for APIS, data, DevOps tools
* How to install it:
> Go to: https://www.python.org/downloads/
> Download the latest version
> During installation, check the box that says "Add Python to PATH"
> Open a terminal and type:
   python --version 
  You should see something like: Python 3.12.1
**4. What is Node.js ?**
> Node.js lets you run JavaScript outside the browser, like on a server or for tools. 
* Why do I use it?
> To run JavaScript tools
> To install packages using npm (Node Package Manager)
* How to install it:
1. Go to: https://nodejs.org/
2. Download the LTS version (Long Term Support)
3. Open the installer and follow the instructions
4. After installation, check it with:
* node --version
* npm --version
Week 3: Programming Basics

Week 4-5: Cloud & Database
Part A: Cloud Computing
1. What is Cloud Computing?
 > Cloud computing means using someone else's computers (servers) over the internet to store data or run applications - instead of using your own computer.
*  3 Cloud Service Models:
1. IaaS: Infrastructure as a Service. You rent servers, storage and networking. Example: Microsoft Azure Virtual Machine
2. Paas: Platform as a Service. You rent everything you need to build/run apps (no need to manage servers). Examples: Google App Engine
3. SaaS: Software as a Service. You use software through the web. Examples: Gmail, Goole Docs, Zoom.

CLI (Command Line Interface)
Commands I Used:
These commands were used to interact with cloud platforms like Azure or AWS.
 * Azure CLI
 * AWS CLI

Part B: Databases & SQL
* What is a Database?
 > A database is a system that stores and organizes data.
 > SQL (Structure Query Language) is the language used to communicate with relational database
 * SQL commands I Learned:
1. CREATE TABLE: Make a new table
2. INSERT INTO: Add data to a table
3. SELECT: View data from a table
4. WHERE: Filter specific rows
5. UPDATE: Change existing data
6. DELETE: Remove data from a table 

* Example from My "Book Library" Project:

a. Create a table:

> CREATE TABLE books ( id INTEGER PRIMARY KEY, 
                    title TEXT,
                    author TEXT,
                    year INTEGER
                     );

b. Insert books:

> INSERT INTO books( title, author, year)

> VALUES ('The Alchemist', 'Paulo Coelho', 1988)

c. View all books:

> SELECT* FROM books;

d. Find books by author:

> SELECT * FROM books
WHERE author = 'Paulo Coelho';

* Summary:
* * Cloud Computing lets us rent powerful computers and storage through the internet.
* * We used CLI tools to interact with Azure and AWS.
* * Databases store and organize data.
* * SQL helps us add, view, and manage that data.
* * The "Book Library" project helped practice using SQL with real examples


Week 6: APIs (Application Programing Interfaces)
* What is an API?
> An API lets one program talk to another. It acts like a messenger - you send a request, and it sends data back.
  Think of it like:
"Hey SpaceX, give me the latest rocket launch info!"
And the API replies with the data. 
* Tools I Used:
* * Postman - A tool to test APIs without writing code.
* * Python + Requests - Used in a script to get data from APIs and save it.
* * JSON - The format data usually comes in from an API
* **Example: SpaceX API Project:**
1. **Task**: Get information about the latest 5 SpaceX launches.
**Python Script Example:**

> import requests

> import json

> url = "https://api.spacexdata/com/v4/launches/latest"

> response = requests.get(url)

> data = response.json()

> print("Mission Name:", data['name'])

> print("Launch Data:", data['date_utc'])




* **Week 7: DevOps - Docker and CI/CD**
> **What is Docker?**
Docker is a tool that packages your app and all its files into one container. This means it runs the same anywhere - your laptop, another computer, or the cloud.  Think of it like a box with your app and everything it needs inside. 

**My Dockerfile **

#Use Python base image

FROM python:3:10

#Set working directory

WORKDIR/ app

#Copy script into container

COPY script.py

#Install required libraries (if any)

RUN pip install requests

#Run the script

CMB ["python", "script.py"]

**How I used it:**

* Created a Dockerfile
* Built an image:
> docker build -t my-script.

* Ran the container:
> docker run my-script


**What is CI/CD?**
**CI/CD = Continuous integration/continuous Delivery**

It's about automating the testing and deployment of code:
* **CI**: Automatically checks your code when you push to GitHub
* **CD**: Automatically deploys it to a server or cloud

**My GitHub Actions Workflow**

Here's an example Github Actions file (.github/workflows/main.yml):

name: Run Script

on: [push]

jobs:
  build:
    run-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v2
      
      - name: Set up Python
        uses: actions/setup-python@v2
        with:
          python-version: '3.10'

       - name: Install dependencies
          run: pip install requests
 
         name: Run script
          run: python script.py

**What I learned:**
* How to create .yml files for workflows
* How GitHub Actions can automatically run my script when I pus code. 





