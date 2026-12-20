# CS 340 – Client/Server Development Portfolio

## Project Two: Grazioso Salvare Rescue Dashboard
This repository contains my Project Two deliverables for CS 340, including the interactive Plotly Dash dashboard (`ProjectTwoDashboard.ipynb`), the reusable MongoDB CRUD module (`CRUD_Python_Module.py`), and the full project README documentation (`CS 340 Project Two README.docx`).

---

## Portfolio Reflection

### 1. How do you write programs that are maintainable, readable, and adaptable?
Writing maintainable and adaptable code starts with separating responsibilities instead of putting everything into a single script. In this course, building the `AnimalShelter` class inside `CRUD_Python_Module.py` in Project One kept all of the MongoDB connection logic, authentication, and CRUD operations in one isolated module. When I moved to Project Two, I simply imported that class into `ProjectTwoDashboard.ipynb` to power the interactive filters, table, and charts without having to rewrite any database code. I also followed clear naming conventions, added comments where needed, and included error handling so the code is easy to read and debug. In the future, this same CRUD module can be reused for other applications—such as a REST API, a command-line inventory tool, or a different web dashboard—by simply pointing it to a new database or collection.

### 2. How do you approach a problem as a computer scientist?
As a computer scientist, I start by breaking client requirements down into smaller, testable components rather than trying to build the whole system at once. For Grazioso Salvare, that meant setting up and verifying the MongoDB database first, testing the CRUD methods independently, and then building the Dash interface one widget and callback at a time. This project differed from earlier courses because it required connecting multiple layers together using the Model-View-Controller (MVC) pattern—combining a NoSQL database, a Python data-access layer, and a reactive web front end. For future database projects, I would continue starting with clear client specifications, validating queries directly in the shell before integrating them into application code, and designing flexible schemas and indexes around how the end user actually filters and searches the data.

### 3. What do computer scientists do, and why does it matter?
Computer scientists turn raw data and complex business requirements into reliable, practical software tools that solve real-world problems. It matters because well-designed systems save time, reduce human error, and help organizations make better decisions. For a company like Grazioso Salvare, having an interactive dashboard backed by a structured database means staff do not have to manually dig through thousands of shelter records to find qualified rescue dogs. Instead, they can filter by rescue type, compare breed distributions, and check animal locations in seconds, letting them focus their time and resources on training animals and saving lives.

