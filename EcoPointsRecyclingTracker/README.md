# ♻️ Eco-Points Recycling Tracker

A **Java console-based application** designed to encourage eco-friendly behavior by tracking household recycling activities.  
Each recycling event earns *eco-points* based on the weight and type of material recycled, allowing communities to monitor and reward sustainable living.

---

## 🌍 Project Overview

The **Eco-Points Recycling Tracker** allows users to:

- Register households that participate in recycling.
- Log recycling events (material type and weight).
- Automatically calculate *eco-points* (10 points per kilogram).
- View household recycling history and total points.
- Generate reports for the top-performing household and community statistics.
- Save and load all data using Java serialization (`households.ser`).

---

## 🧠 Concepts Used

This project demonstrates:

- **Object-Oriented Programming (OOP)**
  - Encapsulation
  - Composition (Household → RecyclingEvent)
- **File Serialization** for data persistence
- **Collections Framework** (`Map`, `List`)
- **Exception Handling**
- **Date & Time API** (`java.time.LocalDate`)
- **Console-based user interaction**

---

## 

---

## ⚙️ How It Works

### 🏡 1. Register Household

- User provides **ID**, **name**, and **address**.
- Automatically records **join date**.

### ♻️ 2. Log Recycling Event

- Enter **household ID**.
- Specify **material type** and **weight** (in kg).
- Earns **10 points per kg** recycled.

### 📋 3. Display Information

- View all registered households.
- View recycling history of a specific household.

### 📊 4. Reports

- Find the **top household** with the most points.
- Calculate **total community recycling weight**.

### 💾 5. Data Persistence

- All data is saved to `households.ser` when exiting.
- Automatically loaded on startup.

---

## 🖥️ How to Run

### Requirements

- Java 8 or higher
- Any IDE (e.g., IntelliJ IDEA, Eclipse, NetBeans) or terminal

### Steps

1. Clone or download this repository.

2. Compile all `.java` files:
   
   ```bash
   javac *.java
   ```
   
    java EcoPointsRecyclingTracker

**💡 Example Output**

    === Eco-Points Recycling Tracker ===
    1. Register Household
    2. Log Recycling Event
    3. Display Households
    4. Display Household Recycling Events
    5. Generate Reports
    6. Save and Exit
    Choose an option: 1
    
    Enter household ID: H101
    Enter household name: Vignesh
    Enter household address: Chennai
    Household registered successfully on 2025-10-21

## Author

**R. Vignesh Kumar**  
Java Developer | Environmental Enthusiast 🌱
