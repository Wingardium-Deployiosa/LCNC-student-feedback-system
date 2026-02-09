# 🎓 SKCET Course Evaluation Hub (CourseGrid)

> **A real-time, anonymous feedback system for University Courses & Instructors.** > *Built with No-Code technologies: Bubble, Airtable, and n8n.*

![Project Status](https://img.shields.io/badge/Status-Beta-blue) ![Stack](https://img.shields.io/badge/Stack-NoCode-orange) ![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 Table of Contents
1. [Project Overview](#-project-overview)
2. [Key Features](#-key-features)
3. [Technical Architecture](#-technical-architecture-stack)
4. [Data Flow Diagram](#-data-flow)
5. [Database Schema](#-database-schema-airtable)
6. [Setup & Deployment](#-setup--deployment-guide)
7. [How to Use](#-how-to-use)
8. [Future Roadmap](#-future-roadmap)

---

## 🚀 Project Overview

The **SKCET Course Evaluation Hub** is a centralized platform designed to help students discover course insights and provide anonymous feedback. Unlike traditional static forms, this system offers **real-time analytics**, allowing students to see average ratings for both the *Course Material* and the *Instructor* separately.

**Core Goal:** To bridge the gap between student experiences and academic improvements through transparent data.

---

## ✨ Key Features

### 👨‍🎓 For Students (User View)
* **Dynamic Course Catalog:** Browse all available courses in a responsive, card-based grid layout.
* **Dual-Rating System:** View distinct ratings for:
    * 📘 **Course Content:** (Difficulty, relevance, material quality).
    * 👨‍🏫 **Instructor:** (Teaching style, helpfulness, clarity).
* **Search & Filter:** Instantly find courses by **Course Code** (e.g., *CSE-101*) or **Instructor Name**.
* **Visual Analytics:** Color-coded badges (Green/Blue/Gold) for quick assessment of ratings.
* **Real-Time Updates:** Ratings update automatically as new feedback is submitted.

### 🛡️ For Admins (Backend)
* **Data Aggregation:** All feedback is centralized in Airtable.
* **Automated Calculation:** `n8n` workflows handle the math (averaging scores) so the frontend stays fast.
* **Moderation:** Ability to review raw feedback before it impacts the public score.

---

## 🛠 Technical Architecture (Stack)

We use a "Best-in-Class" No-Code stack to ensure scalability and ease of modification.

| Component | Tool | Description |
| :--- | :--- | :--- |
| **Frontend (UI)** | **Bubble.io** | Handles the user interface, Repeating Groups, and visual logic. |
| **Database** | **Airtable** | Acts as the Relational Database (RDBMS). Stores Courses, Instructors, and Reviews. |
| **Automation** | **n8n** | The "Glue" of the system. Triggers when a review is submitted to calculate new averages and update Airtable. |
| **Data Collection** | **JotForm / Native** | (Optional) Used for the raw data entry form if not native to Bubble. |

---

## 🔄 Data Flow

1.  **Input:** Student submits a rating form (1-5 stars).
2.  **Processing:** * Data is sent to **Airtable** (`Reviews` Table).
    * **n8n** webhook triggers:
        * Fetches all reviews for that specific Course ID.
        * Calculates the new **Average Rating**.
3.  **Storage:** n8n updates the `Courses` table in Airtable with the new aggregated numbers.
4.  **Display:** **Bubble** pulls the fresh data via API and displays it in the `Repeating Group` card.

---

## 🗄 Database Schema (Airtable)

To replicate this project, your Airtable Base must have the following tables:

### Table 1: `Courses`
| Field Name | Type | Description |
| :--- | :--- | :--- |
| `Record ID` | Formula | `RECORD_ID()` for API reference. |
| `Course Name` | Single Line Text | e.g., "Data Structures". |
| `Course Code` | Single Line Text | e.g., "CSE-102". |
| `Instructor Name` | Single Line Text | Name of the faculty. |
| `Avg Course Rating` | Number | Calculated average (1.0 - 5.0). |
| `Avg Instructor Rating` | Number | Calculated average (1.0 - 5.0). |
| `Total Reviews` | Number | Count of submissions. |

### Table 2: `Reviews`
| Field Name | Type | Description |
| :--- | :--- | :--- |
| `Linked Course` | Link to Record | Links to the `Courses` table. |
| `Course Rating` | Number | User input (1-5). |
| `Instructor Rating` | Number | User input (1-5). |
| `Comments` | Long Text | Optional qualitative feedback. |

---

## ⚙️ Setup & Deployment Guide

### Phase 1: Airtable
1.  Create a new Base.
2.  Set up the columns exactly as defined in the **Schema** above.
3.  Generate an **API Key** (or Personal Access Token) from Airtable Developer Hub.

### Phase 2: Bubble (Frontend)
1.  **API Connector:** Install the plugin.
2.  **Add API Call:** Create a `GET` call to fetch the `Courses` table.
3.  **UI Design:**
    * Add a **Repeating Group**.
    * Set Data Source to `External API`.
    * Design the **Card Component** (Course Name, Badges, Ratings).

### Phase 3: n8n (Automation)
1.  Create a workflow: **On New Record (Airtable)** -> **Aggregate Data** -> **Update Record (Airtable)**.
2.  Ensure the "Update" node writes the calculated average back to the `Courses` table, not the `Reviews` table.

---

## 📝 How to Use

### Searching for a Course
1.  Navigate to the **Dashboard**.
2.  Use the **Search Bar** to type a course code (e.g., "CSE").
3.  The grid will filter automatically.

### Interpreting the Cards
* **Green Badge:** Course Material Rating.
* **Blue Badge:** Instructor Rating.
* **Progress Bars:** Visual representation of Difficulty vs. Satisfaction.

---

## 🔮 Future Roadmap

* [ ] **Authentication:** Add Student Login (School Email) to prevent spam voting.
* [ ] **Detailed Pages:** Clicking a card opens a detailed view with written comments.
* [ ] **Sentiment Analysis:** Use AI to tag comments as "Positive", "Neutral", or "Negative".
* [ ] **Admin Dashboard:** A secured page for faculty to view private feedback.

---

## 🤝 Contributing

1.  Clone the project concept.
2.  Test the **n8n** workflows for edge cases (e.g., what happens if a course has 0 reviews?).
3.  Submit a Pull Request or Issue for UI improvements.

---

*Documentation maintained by the SKCET Development Team.*
