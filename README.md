# BodBot

A full-stack fitness web application that lets users create accounts, log workouts, and receive personalized exercise recommendations. Built with Java Servlets, SQL, and CSV-based datasets, BodBot simulates the core functionality of a production fitness tracker.

## Features
- **Authentication system** — register, login, and manage users  
- **Workout logging** — add, view, and remove custom workouts  
- **Personalized recommendations** — recommend workouts based on user profile and history (powered by AWS Personalize)  
- **Data storage** — SQL schema with CSV imports for workouts and user data  
- **Java web app architecture** — Servlets, controllers, models, repositories, and services  

## Tech Stack
- **Backend:** Java (Servlets, JDBC)  
- **Frontend:** JSP / HTML  
- **Database:** MySQL (with `setup.sql` script)  
- **Build Tools:** Apache Tomcat / Gradle  
- **Cloud Integration:** AWS Personalize, AWS S3  

## Project Structure
```
src/main/java/final_project/
    ├── UserController.java
    ├── WorkoutController.java
    ├── LoginServlet.java
    ├── RegisterServlet.java
    └── AWSRecommendationClient.java
src/main/webapp/
    ├── WEB-INF/
    ├── META-INF/
    └── JSP views
```

## Setup
1. Clone the repo:
   ```bash
   git clone https://github.com/drewcarroll/bodbot.git
   cd bodbot
   ```
2. Import `setup.sql` into your MySQL database.  
3. Configure `JDBCConnector.java` with your DB credentials.  
4. Set up the following environment variables for AWS integration:  
   ```bash
   export AWS_ACCESS_KEY_ID=your_access_key
   export AWS_SECRET_ACCESS_KEY=your_secret_key
   ```
   (or configure them in your IDE run configuration or server settings)  
5. Deploy to Tomcat and run locally.  
