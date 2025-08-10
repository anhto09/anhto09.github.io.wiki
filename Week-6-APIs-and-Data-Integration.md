# Week 6: APIs and Integration

---

## Welcome Interns!

Welcome to Week 6 at DBZen! Building on your foundational database knowledge, this week focuses on how applications communicate with each other via APIs (Application Programming Interfaces). APIs are the invisible bridges that let software systems exchange data and interact seamlessly. Understanding APIs is key to grasping modern software architecture and data flow.

---

## Theme  
**Data Exchange + System Interaction**

## Goal  
Learn how applications communicate by consuming public APIs and handling data exchange.

---

## DBZEN Intro: The Language of Connectivity

- **Data Flow:** Data rarely exists in isolation; it constantly moves between systems, services, and applications.  
- **Bridges of Communication:** APIs define standardized "rules" and "languages" that enable systems to understand and exchange data.  
- **Zenith of Interaction:** Learn to send requests to external services, receive responses, and process provided data.  
- **Exchange Formats:** Focus on JSON as the primary data exchange format over APIs, building on your Week 5 knowledge.  
- **Navigating External Services:** Gain hands-on experience with real-world public APIs and integrating diverse data sources.

---

## Weekly Task Plan

### Phase 1: API Fundamentals & Exploration (Days 1-2)

#### 1. Understanding APIs and HTTP  
- Learn what an API is and why it's used.  
- Understand HTTP basics (GET, POST, PUT, DELETE).  
- Study the request/response cycle and JSON data format.  
- **Action:**  
  - Read articles/videos on "What is an API?" and HTTP methods.  
  - Review Week 5 notes on JSON.  
- **Goal:** Gain a solid conceptual understanding of APIs and HTTP.

#### 2. Postman for API Interaction  
- Install [Postman](https://www.postman.com/) desktop app.  
- Choose 1-2 public APIs to explore:  
  - Weather API (e.g., OpenWeatherMap - requires API key)  
  - SpaceX API (no key needed)  
  - PokéAPI (no key needed)  
- Practice sending GET requests to endpoints.  
- Analyze HTTP status codes and JSON responses.  
- **Goal:** Become proficient in using Postman to explore and understand API responses.

---

### Phase 2: Coding API Interactions & Data Handling (Days 3-4)

#### 3. Write Code to Fetch API Data  
- Choose Python (using `requests`) or JavaScript (using `fetch`) for your script.  
- Select an API you tested in Postman.  
- Write code to:  
  - Send HTTP GET requests.  
  - Handle responses.  
  - Parse JSON into data structures.  
  - Log key information (e.g., "Rocket name is...", "Launch date was...").  
- **Goal:** Successfully fetch and parse JSON data programmatically.

#### 4. Create Basic JSON Parser & Save to CSV  
- Extend your script to extract key fields (e.g., mission_name, launch_date_utc, rocket_name).  
- Save extracted data to a CSV file with headers.  
  - Python: use the `csv` module.  
  - JavaScript: format CSV manually or use a library (if allowed).  
- Add comments on how this data could later be imported into a database (PostgreSQL/SQLite).  
- **Goal:** Extract and save JSON API data into structured CSV files.

---

### Phase 3: Documentation & Sharing (Day 5)

#### 5. Update GitHub with Code & Documentation  
- Create a new folder in your GitHub repo (e.g., `week6_api_integration`).  
- Include:  
  - Your code files (Python/JavaScript).  
  - Screenshots of Postman requests/responses.  
  - Sample generated CSV files.  
  - A README.md detailing:  
    - Project purpose and APIs used.  
    - How to run your code.  
    - JSON and CSV structure explanations.  
    - Why APIs and JSON matter; connection to databases.  
- Commit often with meaningful messages.  
- **Goal:** Produce a well-documented repo showcasing your API work.

#### 6. Blog Post Recap  
- Write a blog post covering:  
  - Intro to APIs and their importance.  
  - Your journey: Postman exploration → coding → CSV creation.  
  - JSON data structure and why it fits APIs.  
  - Example data fetched and transformed.  
  - Why use APIs instead of direct DB access?  
  - Challenges faced and solutions.  
- **Goal:** Deliver a clear, reflective blog post demonstrating your understanding.

#### 7. Video Recap  
- Create a 4-7 minute video showing:  
  - Brief API intro and role in data exchange.  
  - Screen share: Postman GET request & JSON response.  
  - Running your script to fetch data and produce CSV.  
  - Explain request → JSON → parsing → saving flow.  
  - Key takeaways and connection to database concepts.  
- **Goal:** Provide an engaging, clear demonstration of your API integration.

---

## Important Notes

- **Focus on the "Why":** Understand API design and their ecosystem role beyond just implementation.  
- **Error Handling:** Prepare your code to handle failed requests or unexpected responses.  
- **API Keys:** Some APIs require keys—do not commit your keys to GitHub! Use environment variables or config files excluded from version control.  
- **Ask Questions:** Reach out if you get stuck; API work can be tricky.