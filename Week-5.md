# Week 6 – APIs and Integration

Welcome, Interns! This week, we’ll learn how different applications talk to each other using APIs (Application Programming Interfaces). Think of APIs as invisible bridges that let software share information and work together. If you understand APIs, you’ll understand a big part of how modern software systems connect and exchange data.

---

## Theme  
**Data Exchange + System Interaction**

## Goal  
Learn how to use public APIs to get data, work with it, and share it.

---

## Key Ideas  
- Data is always moving — between systems, services, and apps.  
- APIs set the rules for how these systems talk to each other.  
- You’ll learn how to send a request to an API, get a response back, and work with that data.  
- We’ll use JSON (a standard data format you learned about in Week 5).  
- You’ll practice with real public APIs and bring data from different sources together.

---

## Weekly Plan

### Phase 1 – Learn the Basics (Days 1–2)  

**What is an API?**  
- Understand what APIs do and why they’re important.  
- Learn the basics of HTTP methods:  
  - GET (get data)  
  - POST (send data)  
  - PUT (update)  
  - DELETE (remove)  
- Learn how requests and responses work, and how JSON fits into this.

**Action:**  
- Watch or read “What is an API?” resources.  
- Review Week 5 JSON notes.

**Goal:** Have a clear understanding of how APIs and HTTP work.

---

**Using Postman**  
- Install Postman (a tool to test APIs).  
- Try out 1–2 public APIs such as:  
  - Weather API (needs API key)  
  - SpaceX API (no key needed)  
  - PokéAPI (no key needed)  
- Practice sending GET requests and looking at the JSON data that comes back.  
- Learn what HTTP status codes mean (e.g., 200 = OK).

**Goal:** Be comfortable using Postman to explore and understand API responses.

---

### Phase 2 – Coding with APIs (Days 3–4)  

**Fetch API Data with Code**  
- Pick Python (with `requests` library) or JavaScript (with `fetch`).  
- Choose an API you tested in Postman.  
- Write code that:  
  - Sends a GET request.  
  - Handles the response.  
  - Reads JSON and turns it into data your program can use.  
  - Logs important info (e.g., rocket name, launch date).

**Goal:** Fetch and read JSON data in your code.

---

**Save API Data to CSV**  
- Update your code to pull out specific data (e.g., mission name, launch date, rocket name).  
- Save that data into a CSV file.  
  - Python: use the `csv` module.  
  - JavaScript: write CSV manually or use a library (if allowed).  
- Add notes on how this could be stored in a database later.

**Goal:** Create a CSV file from API data.

---

### Phase 3 – Share Your Work (Day 5)  

**Update GitHub**  
- Make a new folder in your repo (e.g., `week6_api_integration`).  
- Add:  
  - Your code files.  
  - Screenshots from Postman.  
  - Example CSV files.  
  - A README with:  
    - What the project is about.  
    - Which APIs you used.  
    - How to run your code.  
    - How JSON and CSV work in this project.  
- Commit regularly with clear messages.

**Goal:** Have a complete, documented GitHub project.

---

**Blog Post Recap**  
Write a post that explains:  
- What APIs are and why they matter.  
- Your steps from Postman to code to CSV.  
- Why JSON is used with APIs.  
- Example data you worked with.  
- Why APIs are often better than connecting directly to databases.  
- Any problems you had and how you fixed them.

**Goal:** Share your understanding in a clear, reflective blog post.

---

**Video Recap**  
Make a 4–7 minute video showing:  
- Quick API intro.  
- Postman request and JSON response.  
- Your script running and creating a CSV file.  
- How the process works step‑by‑step.  
- Main takeaways and connection to databases.

**Goal:** Create an engaging visual walkthrough of your API work.

---

## Important Tips  
- Understand the “why” — don’t just copy code; know what it’s doing.  
- Handle errors — your code should work even if the API doesn’t respond as expected.  
- Keep API keys private — never post them on GitHub.  
- Ask for help if you get stuck — APIs can be tricky at first.
