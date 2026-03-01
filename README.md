🇮🇳 GovScheme India
Smart Government Scheme Eligibility Checker

Day 2/30 — Real World Projects Challenge

GovScheme India is a lightweight, high-performance web application that helps Indian citizens quickly determine which government schemes they may be eligible for based on their demographic profile.

Instead of manually reading long policy documents, users receive instant eligibility results powered by a structured rule engine.

# Problem

Information about government schemes is:

Scattered across multiple portals

Written in complex eligibility language

Difficult to interpret quickly

Often confusing for first-time applicants

As a result, many eligible citizens never apply.

# Solution

GovScheme India simplifies scheme discovery through a structured, rule-based eligibility system.

Users enter:

Age

Income

State

Occupation

Gender

Education

The system evaluates these inputs against modeled scheme criteria and instantly displays eligibility results — along with transparent reasoning.

# Core Features
# Intelligent Rule Engine

Validates eligibility across multiple constraints simultaneously rather than using hardcoded checks.

# Education-Aware Logic

Implements hierarchical qualification rules.
For example:
If a scheme requires 12th Pass, a Graduate is automatically treated as eligible.

# Real-Time Filtering

Instant search by scheme name and toggle between Central and State schemes.

# Shareable Summary

Users can copy their eligibility results in one click for sharing with family or community members.
# Privacy First

No user data is stored.
All eligibility checks are processed dynamically in real time.

# Fully Responsive

Optimized for mobile, tablet, and desktop devices.

# System Architecture

The project is structured into modular backend and frontend layers.

Backend (FastAPI)

Handles eligibility computation

Serves scheme dataset

Applies rule engine logic

Manages API responses

Frontend

Interactive user form

Real-time filtering

Eligibility display

Clean UI animations

🛠 Tech Stack

Backend

Python 3

FastAPI

Pydantic

Uvicorn

Frontend

Tailwind CSS

Vanilla JavaScript

CSS3 Animations

📁 Project Structure
backend/
│
├── main.py              # FastAPI application entry point
├── eligibility.py       # Rule engine logic
├── schemes.json         # Structured scheme database
└── requirements.txt     # Dependencies

frontend/
│
├── index.html           # UI layout
├── styles.css           # Visual design
└── script.js            # API interaction logic

README.md
# Installation Guide
1️⃣ Clone the Repository
git clone https://github.com/Rithish-2914/GOVTSCHOLAR
2️⃣ Install Dependencies
cd backend
pip install -r requirements.txt
3️⃣ Run the Application
python main.py

Or using Uvicorn:

uvicorn main:app --reload
4️⃣ Access the App

Open your browser:

http://localhost:8000
# Example Use Case

Input:

Age: 22

Income: ₹1,80,000

State: Telangana

Education: Graduate

Output:

List of eligible schemes

Clear explanation of eligibility criteria

Transparent reasoning for non-eligible schemes

# Project Philosophy

This project focuses on structured logic and explainable decision systems rather than static information portals.

The goal is to:

Reduce friction in public benefit access

Demonstrate rule-based modeling

Build scalable decision frameworks

Keep the system lightweight and understandable

# Disclaimer

This application provides guidance based on publicly available scheme criteria.
Users should verify eligibility and application details on official government portals before applying.

# Author

Developed by Bajjuri Rithish
GitHub: https://github.com/Rithish-2914

Built as part of the 30 Days 30 Projects Challenge.