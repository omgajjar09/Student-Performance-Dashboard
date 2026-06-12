# 🎓 Student Performance Dashboard

## 📌 Project Overview

The Student Performance Dashboard is an interactive Power BI solution designed to analyze and monitor student academic performance, attendance records, behavioral activities, and individual student profiles.

The dashboard provides educators and administrators with actionable insights to identify high-performing students, monitor attendance trends, analyze behavioral patterns, and evaluate academic progress across different classes and subjects.

---

# 🎯 Project Objectives

- Monitor overall student performance.
- Analyze attendance percentage across students.
- Track behavioral incidents and trends.
- Identify high and low performers.
- Explore detailed student-level insights.
- Enable interactive filtering and drill-through analysis.

---

# 📂 Dataset Information

The project uses four datasets:

| Table Name | Description |
|------------|-------------|
| Students | Student demographic information |
| Scores | Academic performance records |
| Attendance | Student attendance records |
| Behavior | Student behavior records |

---

# 🗄️ Data Model

## Table Structure

### Students

| Column |
|----------|
| StudentID |
| Name |
| Gender |
| Class |
| Section |

### Scores

| Column |
|----------|
| StudentID |
| Subject |
| ExamType |
| Score |
| MaxScore |
| Term |

### Attendance

| Column |
|----------|
| StudentID |
| Date |
| Status |
| Reason |

### Behavior

| Column |
|----------|
| StudentID |
| Date |
| BehaviorType |
| Notes |

---

# 🔑 Primary Keys & Foreign Keys

## Primary Key

The Students table acts as the master table.

| Table | Primary Key |
|---------|------------|
| Students | StudentID |

### Why StudentID is Primary Key?

- Every student has a unique ID.
- No duplicate StudentID values exist.
- Used to connect all related tables.

---

## Foreign Keys

### Scores Table

| Foreign Key |
|-------------|
| StudentID |

Relationship:

Students[StudentID] → Scores[StudentID]

---

### Attendance Table

| Foreign Key |
|-------------|
| StudentID |

Relationship:

Students[StudentID] → Attendance[StudentID]

---

### Behavior Table

| Foreign Key |
|-------------|
| StudentID |

Relationship:

Students[StudentID] → Behavior[StudentID]

---

# 🔗 Relationships

Students acts as the dimension table and all other tables act as fact tables.

Students (1) ─────── (*) Scores

Students (1) ─────── (*) Attendance

Students (1) ─────── (*) Behavior

Relationship Type:

- One-to-Many (1:*)
- Single Direction Filtering

---

# 📊 Dashboard Pages

## 1️⃣ Overview Dashboard

The Overview page provides a high-level summary of student performance.

### KPI Cards

- Total Students
- Average Attendance %
- Average Score %
- Total Behavior Count

### Visuals

#### Average Score by Subject

Displays average academic performance across subjects.

#### Average Score by Class

Compares performance across different classes.

#### Performance Trend by Term

Tracks score trends across academic terms.

#### Behavior Type Distribution

Shows behavior category distribution using a donut chart.

#### Top 5 Students by Average Score

Highlights top-performing students.

### Navigation

- Overview
- Student Analysis
- Behavior Insights
- Student Profile

---

## 2️⃣ Student Analysis

This page focuses on detailed student performance analysis.

### KPI Cards

- Total Students
- Average Attendance %
- Average Score %
- High Performers
- Low Performers

### Visuals

#### Student Performance Table

Includes:

- Student Name
- Class
- Section
- Attendance %
- Average Score %

#### Performance Category Distribution

Categories:

- High
- Medium
- Low

#### Average Score by Gender

Compares academic performance between male and female students.

---

## 3️⃣ Behavior Insights

This page analyzes student behavior and attendance trends.

### KPI Cards

- Total Behavior Count
- Disruptive Count
- Helpful Count
- Absent Without Reason Count
- Late Count
- Participative Count

### Visuals

#### Behavior Trend by Month

Tracks behavioral records over time.

#### Attendance Trend by Month

Monitors attendance percentage trends.

#### Behavior by Class

Compares behavior incidents across classes.

#### Behavior Type Distribution

Shows proportion of different behavior categories.

---

## 4️⃣ Student Profile

The Student Profile page provides a detailed drill-through view of an individual student.

### Student Information

- Student ID
- Student Name
- Gender
- Section

### KPI Cards

- Attendance %
- Average Score %
- Total Behavior Count
- Performance Category

### Visuals

#### Average Score by Subject

Displays subject-wise academic performance.

#### Recent Behavior Records

Shows:

- Year
- Month
- Day
- Behavior Type
- Notes

---

# 🎨 Dashboard Features

- Interactive Navigation Menu
- KPI Cards
- Bar Charts
- Line Charts
- Donut Charts
- Student Drill-through Page
- Dynamic Filtering
- Responsive Layout
- Clean Educational Theme

---

# 💡 Key Insights

- Attendance remains consistently above 90%.
- Academic performance averages around 50%.
- Behavioral records are evenly distributed across categories.
- Performance varies across classes and subjects.
- Student Profile page enables detailed individual analysis.

---

# 🛠️ Tools Used

- Power BI Desktop
- Power Query
- DAX
- Data Modeling
- Data Visualization

---

# ✅ Conclusion

The Student Performance Dashboard provides a comprehensive view of academic achievement, attendance behavior, and student engagement. Through interactive visualizations and drill-through functionality, educators can quickly identify trends, monitor student progress, and make data-driven decisions to improve educational outcomes.
