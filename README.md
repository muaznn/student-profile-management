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
