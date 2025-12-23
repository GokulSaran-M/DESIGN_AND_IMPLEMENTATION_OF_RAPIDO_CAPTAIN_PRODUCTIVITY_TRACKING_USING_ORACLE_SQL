# Design and Implementation of Rapido Captain Productivity Tracking using Oracle SQL

## Introduction

This project simulates a **Rapido-like ride-hailing system** to track **captain (driver) productivity**
using **Oracle SQL**.

The system stores ride details, login/logout sessions, and generates
**daily productivity reports** for performance analysis and management insights.

---

## Business Problems Solved

-> How many hours does a captain actively work per day?
-> How many rides are completed vs cancelled?
-> How much does each captain earn daily?
-> Which captains are highly productive?
-> How can management view real-time performance?

---

## Project Objectives

-> Design a relational database for captains, rides, and login sessions
-> Track earnings, ratings, and online working hours
-> Automate daily productivity report generation
-> Provide real-time analytics using SQL views

---

## Entities & Relationships

-> **Captains** → Own rides and login sessions  
-> **Rides** → Linked to captains  
-> **Login_Sessions** → Track online working hours  
-> **Daily_Reports** → Stores summarized daily productivity

---

## Database Tables

-> Captains
-> Rides
-> Login_Sessions
-> Daily_Reports

All tables are created using **Oracle SQL (DDL)**.

---

## SQL Implementation

### Stored Procedure
-> Automatically generates daily productivity reports
-> Calculates:
  -> Total rides
  -> Earnings
  -> Active login hours
  -> Ratings

### SQL View
-> Provides **real-time productivity summary**
-> Used for management-level analytics

---

## ▶️ How to Run the Project (Oracle APEX)

This project is executed using **Oracle APEX** with an Oracle Database backend.

---


### 🔹 Step 1: Open Oracle APEX
1. Log in to **Oracle APEX**
2. Select your **Workspace**
3. Go to **SQL Workshop → SQL Scripts / SQL Commands**

---

### 🔹 Step 2: Execute SQL Files (IN THIS ORDER)

Execute the following SQL files from the `SQL_Scripts` folder **one by one**:

```text
captains.sql
rides.sql
login_details.sql
daily_reports.sql
stored_procedure_daily_reports.sql
view_captain_productivity.sql
```
---

### 🔹 Step 3: View Results

Daily Productivity Report (Fixed Data)
```
SELECT * FROM DAILY_REPORTS;
```

Real-Time Productivity Summary
```
SELECT * FROM V_CAPTAIN_PRODUCTIVITY;
```

---

## Reports Screenshots

### Daily Productivity Report Output
![Daily Reports Output](Screenshots/daily_reports_output.png)

### Real-Time Productivity View
![Productivity View Output](Screenshots/productivity_view_output.png)

---

## Results

-> Daily productivity reports generated successfully
-> Real-time insights available through SQL views
-> Accurate tracking of earnings, rides, and working hours

---

## Conclusion

This project successfully:

1. Captures ride and login session details
2. Tracks earnings, ratings, and productivity
3. Provides fixed daily snapshots using Daily_Reports
4. Enables real-time analytics using SQL views

---

## Tools & Technologies

-> Oracle SQL Apex
-> Microsoft Excel
-> GitHub






