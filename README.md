# BodBot

A full-stack fitness web application that lets users create accounts, log workouts, and receive personalized exercise recommendations. Built with Java Servlets, SQL, and CSV-based datasets, BodBot simulates the core functionality of a production fitness tracker.

## Features
- 🔑 **Authentication system** — register, login, and manage users  
- 🏋️ **Workout logging** — add, view, and remove custom workouts  
- 📊 **Personalized recommendations** — recommend workouts based on user profile and history  
- 🗄️ **Data storage** — SQL schema with CSV imports for workouts and user data  
- 🌐 **Java web app architecture** — Servlets, controllers, models, repositories, and services  

## Tech Stack
- **Backend:** Java (Servlets, JDBC)  
- **Frontend:** JSP / HTML  
- **Database:** MySQL (with `setup.sql` script)  
- **Build Tools:** Apache Tomcat / Gradle  

## Project Structure
```
src/main/java/final_project/
    ├── UserController.java
    ├── WorkoutController.java
    ├── LoginServlet.java
    ├── RegisterServlet.java
    └── ...
src/main/webapp/
    ├── WEB-INF/
    ├── META-INF/
    └── JSP views
```

## Setup
1. Clone the repo:
   ```bash
   git clone https://github.com/YOURUSERNAME/bodbot.git
   cd bodbot
   ```
2. Import `setup.sql` into your MySQL database.  
3. Configure `JDBCConnector.java` with your DB credentials.  
4. Deploy to Tomcat and run locally.  
