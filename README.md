# Student Profile Management Web Application

A solo-built Java EE web application for creating, viewing, updating, and deleting student profiles. Designed using the **Model–View–Controller (MVC)** pattern with Java Servlets, JSP, JavaBeans, and an Apache Derby (Java DB) relational database.

## Features
- **Create Profiles:** Submit and store new student records through a structured web form (`new.jsp` / `profile.jsp`).
- **View Directory & Details:** Browse all saved student profiles (`viewProfiles.jsp`) and inspect individual profile details (`display.jsp`).
- **Update & Delete Records:** Edit existing profile details (`edit.jsp`) and remove records (`delete.jsp`) with persistent database updates.
- **Custom UI Styling:** Styled interface built with custom CSS (`style.css`).

## Tech Stack
- **Front-End:** JSP, HTML5, CSS3
- **Back-End:** Java EE (Servlets, JavaBeans), GlassFish Server
- **Database:** Apache Derby (Java DB) via JDBC
- **Build & IDE:** Apache Ant, NetBeans IDE

## Project Structure
```text
├── PersonalProfileV2/
│   ├── src/java/
│   │   ├── StudentProfileServlet.java       # Controller: handles HTTP requests & JDBC operations
│   │   └── profile/bean/
│   │       └── ProfileBean.java             # Model: encapsulates student profile data
│   └── web/
│       ├── index.html                       # Landing page
│       ├── new.jsp / profile.jsp            # Create profile forms
│       ├── viewProfiles.jsp                 # List all student profiles
│       ├── display.jsp                      # Individual profile view
│       ├── edit.jsp                         # Update profile form
│       ├── delete.jsp                       # Delete confirmation/action
│       ├── style.css                        # Application stylesheet
│       └── WEB-INF/web.xml                  # Servlet deployment descriptor
└── StudentProfile -db-/                     # Apache Derby database files
```
## Setup & Running Locally
1. Prerequisites: Install JDK, NetBeans IDE (with Java Web & EE support), GlassFish Server, and Apache Derby (Java DB).

2. Database Setup:
   - Start the Java DB (Apache Derby) server in NetBeans (Services > Databases > Java DB).
   - Connect to the StudentProfile database (or import the schema using the database credentials configured in StudentProfileServlet.java).

3. Open & Run Project:
   - Open the PersonalProfileV2 folder in NetBeans IDE.
   - Verify the JDBC connection URL, username, and password in StudentProfileServlet.java (and JSP database calls, if any).
   - Right-click the project and select Clean and Build, then Run on GlassFish Server.

4. Access the App: Open http://localhost:8080/PersonalProfile/ in your browser.

## Screenshots

1. Home Screen
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/00a33455-23b4-46ef-9d26-6c16d62fdd6a" />

2. Register a Student
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/bf22f938-980c-4ccb-86d6-ff68b5fe26f1" />

3. Registered Student List
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/0b0f65b7-cd01-4f1e-a0b5-b5c76825aef8" />
