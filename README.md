# MINOR_PROJECT_1

# 📊 GroupDNA – WhatsApp Chat Analyzer

> **"Spotify Wrapped, but for your WhatsApp group."**

GroupDNA is a Python-based analytics project that transforms a raw WhatsApp chat export into an interactive personality and activity report. The project analyzes group conversations, identifies messaging patterns, discovers frequently used words, detects participant behavior, and generates insightful statistics using only **Python Fundamentals** and **NumPy**.

This project was developed as part of an industry-oriented minor project to demonstrate real-world data parsing, text analysis, and behavioral analytics without relying on advanced data analysis libraries like Pandas.

---

## 🚀 Features

- 📂 Parses exported WhatsApp chat files (`.txt`)
- 👥 Displays complete group overview
- 📅 Finds the busiest day and most active hour
- 🔥 Generates a NumPy-based activity heatmap
- 💬 Identifies the most frequently used words
- ⏱️ Calculates participant response times
- 😴 Detects longest silent streaks
- 🎭 Assigns personality archetypes to each participant
- 📊 Produces a clean, well-formatted console report

---

## 🛠️ Technologies Used

- Python 3
- NumPy
- datetime module
- File Handling
- String Processing
- Dictionaries
- Lists
- Sets
- Functions

---

## 📁 Dataset

The project works with exported WhatsApp chat files in `.txt` format.

Expected format:

```
DD/MM/YY, HH:MM - Sender: Message
```

The parser also handles:

- ✅ System messages
- ✅ Deleted messages
- ✅ `<Media omitted>` entries
- ✅ Multi-line messages
- ✅ Empty lines

---

## 📈 Project Workflow

```
WhatsApp Chat (.txt)
        │
        ▼
 Read & Parse Messages
        │
        ▼
 Data Cleaning
        │
        ▼
 Statistical Analysis
        │
        ▼
 Activity Heatmap
        │
        ▼
 Word Frequency Analysis
        │
        ▼
 Response Time Analysis
        │
        ▼
 Personality Detection
        │
        ▼
 Final Analytics Report
```

---

## 📌 Personality Archetypes

The project identifies different participant personalities, including:

- 💥 The Spammer
- 🌙 The Night Owl
- ❤️ The Group Mom
- 📖 The Storyteller
- 🎭 The Drama Queen
- 👻 The Ghost
- 😂 The Comedian
- ❓ The Question Master

---

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Text Parsing
- File Handling
- Data Cleaning
- String Manipulation
- NumPy Arrays
- Behavioral Data Analysis
- Dictionary-Based Frequency Analysis
- Date & Time Processing
- Modular Programming
- Console Report Formatting

---

## ⚠️ Project Constraints

This project intentionally avoids high-level data analysis libraries.

**Not Used:**

- ❌ Pandas
- ❌ Matplotlib
- ❌ Seaborn
- ❌ Plotly
- ❌ Regular Expressions (`re`)
- ❌ collections.Counter
- ❌ Machine Learning Libraries

The objective was to build the complete analytics pipeline using only Python fundamentals and NumPy.

---

## 📷 Sample Output

The generated report includes:

- Group Overview
- Message Statistics
- Activity Heatmap
- Top Words
- Response Analysis
- Silent Streaks
- Personality Archetypes

---

## 🤝 Acknowledgements

Some concepts such as `datetime` calculations and specific NumPy operations were explored with the assistance of AI for learning purposes. All project logic, implementation, debugging, and customization were completed as part of the project development process.

---

## ⭐ If you like this project

Feel free to ⭐ star the repository and share your feedback!
