# Hands-on Activity 1: Development Environment, GitHub Repository and Web Architecture Diagram

**Web Systems and Technologies • BSIT – 3rd Year • Prelim • Week 1**

---

## Table of Contents

1. [Activity Information](#1-activity-information)
2. [Student Information](#2-student-information)
3. [Activity Overview](#3-activity-overview)
4. [Learning Objectives](#4-learning-objectives)
5. [Development Environment and Installed Tools](#5-development-environment-and-installed-tools)
6. [Development Tool Verification](#6-development-tool-verification)
7. [Screenshots of Development Tools](#7-screenshots-of-development-tools)
8. [Existing Web Application Analysis](#8-existing-web-application-analysis)
9. [Web Architecture Diagram](#9-web-architecture-diagram)
10. [Web Architecture Explanation](#10-web-architecture-explanation)
11. [Learning Reflection](#11-learning-reflection)
12. [GitHub Repository Information](#12-github-repository-information)

---

## 1. Activity Information

| Field | Details |
| --- | --- |
| **Subject** | Web Systems and Technologies |
| **Course** | BSIT – 3rd Year |
| **Term** | Prelim |
| **Week** | 1 |
| **Activity** | Hands-on Activity 1 |
| **Activity Title** | Development Environment, GitHub Repository and Web Architecture Diagram |
| **Activity Type** | Individual Laboratory Activity |
| **Total Points** | 100 |

---

## 2. Student Information

| Field | Details |
| --- | --- |
| **Student Name** | [YOUR FULL NAME] |
| **Course and Section** | [YOUR SECTION] |
| **GitHub Username** | [YOUR GITHUB USERNAME] |

---

## 3. Activity Overview

This laboratory activity prepares me for the rest of the Web Systems and Technologies course. It has four parts:

1. **Set up the development environment.** Install and verify the tools used for web development: Visual Studio Code, Git, PHP, Composer, Node.js, NPM, Postman, and Google Chrome.
2. **Create and organize a GitHub repository.** Create a repository named `WST-Lastname-Firstname`, clone it, organize the Week 1 files, and push them to GitHub.
3. **Analyze an existing web application.** Study **Google Classroom** and describe its purpose, users, frontend features, possible backend processes, possible database content, and client–server communication.
4. **Design a web architecture.** Draw a three-tier architecture diagram for a proposed **Task Management Web Service** that uses a Laravel REST API and a MySQL database.

> **Scope note:** This activity is about *planning and documentation*. No functional Task Management application was built, and the diagram represents a **proposed design only**.

---

## 4. Learning Objectives

After completing this activity, I should be able to:

- Install the core web development tools and verify them using terminal commands.
- Explain what each tool does and where it fits in a web development workflow.
- Create a GitHub repository, clone it, and organize project files using a clear folder structure.
- Use basic Git commands (`git status`, `git add`, `git commit`, `git push`) to save and upload work.
- Identify the frontend, backend, database, and communication parts of an existing web application.
- Describe how a client and a server communicate using HTTP/HTTPS requests and responses.
- Explain the presentation, application, and data layers of a three-tier architecture.
- Create a clear web architecture diagram and write documentation that explains it.

---

## 5. Development Environment and Installed Tools

The table below lists the tools required for this course. The **version** column is filled in only after I run the verification commands in Section 6 on my own computer.

| # | Tool | Purpose | How it is used in this subject | Installed Version |
| --- | --- | --- | --- | --- |
| 1 | **Visual Studio Code** | Source code editor | Writing code and Markdown, running the integrated terminal, and working with Git | [Add version] |
| 2 | **Git** | Distributed version control system | Tracking changes and keeping a history of my work | [Add version] |
| 3 | **PHP** | Server-side programming language | Runs the backend code; Laravel is a PHP framework | [Add version] |
| 4 | **Composer** | PHP dependency manager | Installs PHP packages and the Laravel framework | [Add version] |
| 5 | **Node.js** | JavaScript runtime outside the browser | Runs JavaScript tooling and frontend build tools | [Add version] |
| 6 | **NPM** | Node.js package manager | Installs JavaScript libraries and frontend dependencies | [Add version] |
| 7 | **Postman** | API client | Sending requests to REST APIs and inspecting responses | [Add version] |
| 8 | **Google Chrome** | Web browser with developer tools | Viewing web pages and debugging with DevTools | [Add version] |

### How the tools work together

```text
VS Code  ──(write code)──▶  Git  ──(push)──▶  GitHub
   │
   ├── PHP + Composer   → backend (Laravel REST API)
   ├── Node.js + NPM    → frontend tooling and libraries
   ├── Postman          → test the API
   └── Chrome           → view and debug the web interface
```

---

## 6. Development Tool Verification

The commands below are run in a terminal. In Visual Studio Code, I open the integrated terminal using **Terminal → New Terminal** or the shortcut `` Ctrl + ` ``.

> **How to read the sample outputs:** the examples use `X.Y.Z` for version numbers. The exact numbers, dates, and extra text will be different on each computer, and that is normal.

### 6.1 `git --version`

| Item | Description |
| --- | --- |
| **Purpose** | Confirms that Git is installed and available from the terminal |
| **What it checks** | That the `git` program can be found in the system `PATH` and runs correctly |
| **Successful output** | One line in the form `git version X.Y.Z`. Some systems add extra text, such as `.windows.1` |
| **If it fails** | A message such as *"'git' is not recognized"* or *"command not found"*. Reinstall Git or fix the `PATH`, then reopen the terminal |
| **Screenshot to capture** | The terminal showing the command **and** its output → `screenshots/git-version.png` |

### 6.2 `php --version`

| Item | Description |
| --- | --- |
| **Purpose** | Confirms that PHP is installed and runnable from the terminal |
| **What it checks** | That the PHP command-line interface (CLI) is available and reports its version |
| **Successful output** | A first line beginning with `PHP X.Y.Z (cli)` followed by build details, then lines mentioning the **Zend Engine** |
| **If it fails** | *"'php' is not recognized"* usually means PHP is not installed or its folder is missing from the `PATH` |
| **Screenshot to capture** | The terminal showing the command **and** its output → `screenshots/php-version.png` |

### 6.3 `composer --version`

| Item | Description |
| --- | --- |
| **Purpose** | Confirms that Composer, the PHP dependency manager, is installed |
| **What it checks** | That Composer is available in the `PATH` and that it can run with the installed PHP |
| **Successful output** | A line such as `Composer version X.Y.Z` followed by a release date |
| **If it fails** | Composer needs PHP to work. Verify `php --version` first, then reinstall Composer or fix the `PATH` |
| **Screenshot to capture** | The terminal showing the command **and** its output → `screenshots/composer-version.png` |

### 6.4 `node --version`

| Item | Description |
| --- | --- |
| **Purpose** | Confirms that Node.js is installed |
| **What it checks** | That the Node.js runtime is available and reports its version |
| **Successful output** | A single line with a leading `v`, such as `vX.Y.Z` |
| **If it fails** | Reinstall Node.js (the LTS version is recommended) and reopen the terminal |
| **Screenshot to capture** | The terminal showing the command **and** its output → `screenshots/node-version.png` |

### 6.5 `npm --version`

| Item | Description |
| --- | --- |
| **Purpose** | Confirms that NPM, the Node.js package manager, is installed |
| **What it checks** | That NPM is available, which normally comes bundled with Node.js |
| **Successful output** | A single version number such as `X.Y.Z` (no leading `v`) |
| **If it fails** | Reinstall Node.js, since NPM is installed together with it |
| **Screenshot to capture** | The terminal showing the command **and** its output → `screenshots/npm-version.png` |

### 6.6 Postman

Postman is a desktop application, so it is verified by opening it rather than by a terminal command.

| Item | Description |
| --- | --- |
| **Purpose** | Confirms that Postman is installed and can open and run |
| **How to verify installation** | Launch Postman from the Start menu or Applications folder. Its main window should open without errors. The installed version can usually be found under **Settings → About** or **Help → About** |
| **How to verify it is running** | The main workspace is visible and responsive. An optional test is to create a new **HTTP request**, set the method to `GET`, enter `https://postman-echo.com/get` (a public Postman test service), and click **Send**. A response showing `200 OK` confirms that Postman can send requests |
| **If it fails** | Reinstall Postman, restart the computer, or check the internet connection and sign-in status |
| **Screenshot to capture** | The Postman window open on its main workspace (optionally showing the completed test request) → `screenshots/postman.png` |

### 6.7 Other tools (no terminal command required)

| Tool | Simple check |
| --- | --- |
| **Visual Studio Code** | Open VS Code and check the version under **Help → About**. The integrated terminal (used for the commands above) also confirms it works |
| **Google Chrome** | Open Chrome and enter `chrome://version` in the address bar, or use **Settings → About Chrome** |

### 6.8 Verification Status

| Tool | Command or check | Verified |
| --- | --- | --- |
| Git | `git --version` | ☐ |
| PHP | `php --version` | ☐ |
| Composer | `composer --version` | ☐ |
| Node.js | `node --version` | ☐ |
| NPM | `npm --version` | ☐ |
| Postman | Application opens and runs | ☐ |
| Visual Studio Code | Application opens; integrated terminal works | ☐ |
| Google Chrome | Application opens | ☐ |

---

## 7. Screenshots of Development Tools

All screenshots are stored in the [`screenshots/`](screenshots/) folder.

### Figure 1. Git version

![Git Version](screenshots/git-version.png)

### Figure 2. PHP version

![PHP Version](screenshots/php-version.png)

### Figure 3. Composer version

![Composer Version](screenshots/composer-version.png)

### Figure 4. Node.js version

![Node Version](screenshots/node-version.png)

### Figure 5. NPM version

![NPM Version](screenshots/npm-version.png)

### Figure 6. Postman

![Postman](screenshots/postman.png)

---

## 8. Existing Web Application Analysis

For the existing web application, I analyzed **Google Classroom**. The complete write-up is in [`web-application-analysis.md`](web-application-analysis.md). A summary is shown below.

| Question | Summary |
| --- | --- |
| **What is it and what is its purpose?** | A web-based learning tool where teachers create classes, post materials, assign work, and grade, while students join, submit work, and receive feedback |
| **Who are its intended users?** | Teachers, students, co-teachers, school administrators, and (when enabled) guardians. Each role has different permissions |
| **What frontend features can be identified?** | Class cards, stream, classwork list, people list, grades, comments, file attachments, to-do and calendar views, notifications, and a responsive layout built with HTML, CSS, and JavaScript |
| **What backend processes might be involved?** | Authentication, role-based authorization, class and roster management, assignment and submission handling, grading, file references, and notifications |
| **What information might be stored in its database?** | Users, courses, enrollments, announcements, coursework, submissions, attachments, comments, and notification settings |
| **How does the client communicate with the server?** | Through HTTPS requests and responses, usually exchanging JSON, with sign-in sessions or tokens used to identify the user |

> The backend and database items are **conceptual interpretations**, since I do not have access to Google's internal systems.

---

## 9. Web Architecture Diagram

The diagram below shows a **proposed three-tier architecture** for a **Task Management Web Service**. It uses a browser-based frontend, a Laravel REST API, and a MySQL database.

![Task Management Web Architecture](web-architecture-diagram.png)

### How to read the diagram

| Element | Meaning |
| --- | --- |
| **Blue section** | Presentation Layer (what the user sees and uses) |
| **Purple section** | Application Layer (Laravel backend, REST API, rules, and security) |
| **Green section** | Data Layer (MySQL database and its tables) |
| **Solid orange arrows** | Request flow, from the user toward the database |
| **Dashed dark arrows** | Response flow, from the database back to the user |
| **Numbers 1–8** | The order of the information flow, explained in Section 10 |

---

## 10. Web Architecture Explanation

### 10.1 Why a three-tier architecture?

A **three-tier architecture** divides a web system into three layers, each with a clear responsibility. This is called *separation of concerns*. A change in one layer, such as redesigning the interface, should not require rewriting the other layers.

### 10.2 Presentation Layer (Tier 1)

This is the part the user sees and uses.

| Component | Role |
| --- | --- |
| **User / Client** | The person who creates, views, and updates tasks |
| **Web Browser** | Loads and displays the application and runs its JavaScript |
| **Frontend Application** | The task interface (dashboard, forms, task lists) |
| **HTML** | Defines the page structure |
| **CSS** | Controls layout, colors, and responsive design |
| **JavaScript** | Handles user actions, sends requests to the API, and updates the page using the responses |

The presentation layer does **not** connect directly to the database. It communicates only through the API.

### 10.3 Application Layer (Tier 2)

This layer runs on the server and contains the system's rules.

| Component | Role |
| --- | --- |
| **Laravel Backend Application** | A PHP framework that hosts the server-side code |
| **HTTP/HTTPS Communication** | The entry point that receives requests and returns responses. HTTPS encrypts the data in transit |
| **REST API** | Defined routes and controllers, such as listing, creating, updating, and deleting tasks, returning data as JSON |
| **Authentication and Authorization** | Confirms who the user is and checks what they are allowed to do (for example, a user may only edit their own tasks) |
| **Request Validation** | Checks that incoming data is complete and correctly formatted, such as a required task title or a valid due date |
| **Business Logic** | The task rules, such as which status changes are allowed |
| **Task Management Operations** | Create, view, update, delete, and change the status of tasks |

> **Design note:** In Laravel, authentication is usually checked early through middleware, so the diagram places *Authentication and Authorization* before *Request Validation*. This avoids processing data from users who are not allowed to send it.

### 10.4 Data Layer (Tier 3)

This layer stores the system's data permanently in a **MySQL** relational database.

| Table | Purpose | Example fields |
| --- | --- | --- |
| **Users** | Stores account information | `id`, `name`, `email`, `password` (hashed), `role` |
| **Tasks** | Stores each task | `id`, `title`, `description`, `due_date`, `user_id`, `category_id`, `status_id` |
| **Categories** | Groups tasks (for example, School or Personal) | `id`, `name`, `color`, `user_id` |
| **Task Status Information** | Stores the possible task statuses | `id`, `name` (To Do, In Progress, Completed), `sort_order` |

**Relationships:** one user can have many tasks, one category can contain many tasks, and one status can apply to many tasks. The `Tasks` table links to the other tables through foreign keys (`user_id`, `category_id`, `status_id`).

> The field names are **proposed examples** for planning. A real implementation could name or organize them differently.

### 10.5 Information Flow (Steps 1–8)

| Step | Direction | Description |
| --- | --- | --- |
| **1** | Request | The user interacts with the web browser, for example by clicking *Add Task* |
| **2** | Request | The browser loads the frontend application (HTML, CSS, and JavaScript) |
| **3** | Request | The frontend sends an HTTP/HTTPS request to the Laravel REST API |
| **4** | Request | Laravel checks the user's permission, validates the incoming data, and applies the business logic |
| **5** | Request | Laravel communicates with the MySQL database to read or save records (through Laravel's Eloquent ORM) |
| **6** | Response | The database returns the requested records to Laravel |
| **7** | Response | Laravel processes the results and sends a JSON response back to the frontend |
| **8** | Response | The frontend receives the response and displays the result to the user |

**Example:** When a user adds a task called *"Submit Week 1 activity"*, the browser sends the task data to the API (steps 1–3). Laravel confirms the user is signed in, validates the title and due date, and saves the task in MySQL (steps 4–5). The database confirms the save (step 6), Laravel returns the new task as JSON (step 7), and the frontend adds it to the task list on screen (step 8).

### 10.6 Benefits of This Design

- **Maintainability:** each layer can be updated without rewriting the others.
- **Security:** the database is hidden behind the API, and the server validates and authorizes every request.
- **Reusability:** a REST API returning JSON can later serve a mobile app as well as the web interface.
- **Scalability:** layers can be improved or moved to separate servers when the system grows.
- **Team collaboration:** frontend and backend work can be developed in parallel.

### 10.7 Assumptions and Limitations

- This is a **proposed design**. No Task Management application was developed for this activity.
- Laravel and MySQL were chosen because they are used in this subject. Other technologies could fill the same roles.
- Features such as caching, file uploads, notifications, and deployment are not shown, to keep the diagram focused on the three required layers.

---

## 11. Learning Reflection

<!-- NOTE TO SELF: This reflection is a draft. Read it, edit it, and add anything from your own experience before submitting. -->

**What did I learn from this laboratory activity?**

I used to think that setting up my computer was just the boring part before the real coding starts. This activity showed me that it is part of the work. Running commands like `git --version` and `php --version` taught me how to check that a tool is really working instead of just assuming it is, and I know now that I should do this before starting any project. I also learned how to organize a repository so another person can open it and understand it quickly, and I got practice writing documentation. The most useful part for me was the architecture diagram. Planning the Task Management Web Service layer by layer made me decide what the user sees, what the server decides, and what the database keeps, before writing any code.

**Why is proper web architecture important in application development?**

Without a clear architecture, it is easy to end up with everything mixed together: page design, business rules, and database queries all in the same place. Then a small change, like adding a new field to a form, can break something that looks unrelated. Separating the system into presentation, application, and data layers keeps each part focused on one job. It also helps with security. In my diagram the browser never talks to the database directly. Every request goes through the API, where it is checked and validated first. When I analyzed Google Classroom, I noticed that a teacher and a student see different things on the same page, which only works if the server is making those decisions. Good architecture also makes teamwork easier, since one person can work on the frontend while another works on the API.

**How can Git and GitHub help me in my future development projects?**

Git keeps a history of my work, so if I break something I can go back to a version that worked instead of starting over. Making a commit after each small piece of progress also helps me see how a project grows. GitHub gives me an online backup, so my files are not stuck on one laptop, and I can open the same project on another computer. It will be especially important for group projects and our capstone, because several people can work on the same code without overwriting each other, using branches and pull requests. It also works like a portfolio, since future employers can see the projects I have built and how I organize and document them.

---

## 12. GitHub Repository Information

| Field | Details |
| --- | --- |
| **Repository Name** | `WST-Lastname-Firstname` |
| **GitHub Username** | [YOUR GITHUB USERNAME] |
| **Repository URL** | `https://github.com/[YOUR GITHUB USERNAME]/WST-Lastname-Firstname` |
| **Week 1 Folder URL** | `https://github.com/[YOUR GITHUB USERNAME]/WST-Lastname-Firstname/tree/main/01-prelim/week-01` |
| **Default Branch** | `main` |

### Repository Structure

```text
WST-Lastname-Firstname/
│
├── README.md
│
└── 01-prelim/
    └── week-01/
        ├── README.md
        ├── web-application-analysis.md
        ├── web-architecture-diagram.png
        └── screenshots/
            ├── git-version.png
            ├── php-version.png
            ├── composer-version.png
            ├── node-version.png
            ├── npm-version.png
            └── postman.png
```

### Git Commands Used

| Command | What it does |
| --- | --- |
| `git status` | Shows which files are new, changed, or staged for the next commit |
| `git add .` | Stages all new and changed files in the current folder for the next commit |
| `git commit -m "Complete Week 1 hands-on activity"` | Saves the staged changes as a commit in the local history, with a short message describing the work |
| `git push` | Uploads local commits to the remote repository on GitHub |

### Submission

The URL of the **Week 1 folder** (shown above) is submitted through **Google Classroom**.
