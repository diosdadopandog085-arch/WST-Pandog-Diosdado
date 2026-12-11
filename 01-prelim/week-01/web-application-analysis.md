# Web Application Analysis: Google Classroom

| | |
| --- | --- |
| **Subject** | Web Systems and Technologies |
| **Activity** | Hands-on Activity 1 (Prelim, Week 1) |
| **Application Analyzed** | Google Classroom |
| **Student** | [YOUR FULL NAME] |

---

## Scope and Method

This analysis studies **Google Classroom** as an example of an existing, real-world web application. It is based on:

- what a user can **see and do** in the application (the visible frontend), and
- general **web development knowledge** about how similar systems are usually built.

> **Important note:** I do not have access to Google's internal source code, servers, or database design. The backend processes and database entities described in Questions 4 and 5 are **reasonable, conceptual guesses** about what such a system *might* need. They are written to practice web architecture thinking and should not be read as a description of Google's actual implementation.

Where helpful, I also refer to the **publicly documented Google Classroom API**, which lists the kinds of resources the product manages (such as courses, announcements, coursework, and student submissions). The existence of that documentation helps confirm which *concepts* the product works with, but it does not reveal how Google stores or processes them internally.

---

## 1. What Is Google Classroom and What Is Its Purpose?

**Google Classroom** is a web-based learning management tool created by Google. It lets teachers create online classes, post lessons and announcements, hand out assignments, collect student work, give grades and feedback, and communicate with students in one place. It is available in a web browser and also through mobile apps.

### Main purpose

The core purpose of Google Classroom is to **move everyday classroom activities online** so that teaching and learning can continue smoothly whether students are in the room, at home, or in a blended setup.

### Problems it helps solve

| Classroom problem | How Google Classroom helps |
| --- | --- |
| Paper handouts get lost or arrive late | Materials and assignments are posted online and stay in the class |
| Teachers must collect and track many submissions | Student work is submitted digitally and listed per assignment |
| Students forget deadlines | Due dates appear in the class, in a to-do view, and in reminders |
| Feedback is slow | Teachers can comment and return work online |
| Announcements are hard to share with everyone | One post reaches all enrolled students |

### Example

A teacher creates a class called *"IT 301 – Web Systems"*, posts the syllabus as material, creates an assignment due on Friday, and shares a class code. Students join using the code, open the assignment, upload their work, and press **Turn in**. The teacher then reviews each submission, enters a grade, and returns it with comments.

---

## 2. Who Are Its Intended Users?

Google Classroom serves several groups. Each group has different **roles** and **permissions**, which is an important idea in web application design.

| User group | What they typically do |
| --- | --- |
| **Teachers / instructors** | Create classes, post announcements and assignments, grade work, give feedback, manage the class roster |
| **Students** | Join classes, view materials, complete and submit assignments, read feedback, post questions or comments |
| **Co-teachers / teaching assistants** | Help the main teacher manage the class, depending on the permissions given |
| **School administrators / IT staff** | Manage accounts and settings for an organization, such as a school or university |
| **Parents / guardians** | May receive summaries about a student's work, if the school enables this feature |

### Why roles matter

The same class page does not look or behave the same for everyone. For example:

- A **teacher** sees buttons such as *Create* and *Grade*, and can see every student's submissions.
- A **student** sees their own assignments and can only view or edit **their own** work.

This shows why **authorization** (deciding what each user is allowed to do) is a key concern in a system like this, not just authentication (confirming who the user is).

---

## 3. What Frontend Features Can Be Identified?

The **frontend** is everything the user sees and interacts with in the browser. By using Google Classroom, the following frontend features can be identified.

### 3.1 Navigation and layout

- A **home page** showing the user's classes as cards.
- A **top navigation bar** and a **side menu** for moving between classes, the calendar, and settings.
- Class pages with tabs, such as **Stream**, **Classwork**, **People**, and **Grades** (the names and availability can change depending on the user role and version of the product).
- A **responsive layout** that adjusts to desktop, tablet, and phone screen sizes.

### 3.2 Class interaction features

| Feature | Description | Likely frontend elements |
| --- | --- | --- |
| **Class stream** | A feed of announcements and recent activity | Scrollable list of post cards |
| **Join or create a class** | Enter a class code, or create a new class | Dialog box, text input, buttons |
| **Assignments / classwork** | List of tasks with titles, instructions, and due dates | Lists, expandable sections, date labels |
| **File attachments** | Attach documents, links, or videos | Upload button, file chips, previews |
| **Turn in / unsubmit** | Submit work or take it back | State-based buttons |
| **Comments** | Class and private comments on posts and assignments | Text areas and comment threads |
| **Grades and feedback** | View a grade and the teacher's remarks | Score display, status labels |
| **To-do and calendar views** | See what is due and when | Lists, calendar grid |
| **Notifications** | Alerts about new posts or graded work | Bell icon, badges, email or push messages |

### 3.3 Frontend technologies involved

Every web frontend is built from the same three basic web technologies:

- **HTML** defines the structure (headings, lists, buttons, forms).
- **CSS** controls the appearance (colors, spacing, fonts, responsive behavior).
- **JavaScript** adds behavior: opening dialogs, validating a form before sending it, updating the page without a full reload, and sending requests to the server.

Pages like the class stream appear to **update without reloading the whole page**, which suggests heavy use of JavaScript that requests data in the background and redraws only the parts that changed. This is a common pattern in modern single-page-style web applications.

### 3.4 Usability and accessibility

- Clear icons and consistent buttons make the app easy to learn.
- Status labels such as *Assigned*, *Turned in*, or *Missing* give quick feedback.
- Keyboard navigation and screen-reader support are expected in educational software, although I did not test these in detail for this activity.

---

## 4. What Backend Processes Might Be Involved?

The **backend** runs on servers. It handles rules, security, data, and communication that the user never sees directly. Below are the processes that a system like Google Classroom would **conceptually** need. These are educated guesses, not Google's actual design.

### 4.1 Authentication (who are you?)

When a user signs in, the system must verify their identity. Google Classroom uses **Google Accounts**, so sign-in is likely handled by a central account service. After a successful login, the server gives the browser a **session** or **token** so the user does not need to log in again on every click.

### 4.2 Authorization (what are you allowed to do?)

For every action, the server must check permissions. Example checks:

- Is this user **enrolled** in this class?
- Is this user a **teacher** (allowed to create assignments) or a **student**?
- Does this submission **belong to** the student who is trying to edit it?

Without these checks, one student could view or change another student's work.

### 4.3 Class and roster management

- Creating a class and generating a **join code**.
- Adding or removing students and teachers.
- Handling **invitations** to join a class.

### 4.4 Content management

- Saving **announcements**, **assignments**, and **materials**.
- Organizing coursework under **topics**.
- Storing **due dates**, **point values**, and **instructions**.

### 4.5 Submission handling

A student's assignment goes through **states**. A simplified conceptual flow:

```text
Assigned → (student works) → Turned in → Graded / Returned
                ↑                              │
                └──────── Unsubmitted ←────────┘
```

The backend must enforce these rules. For example, a student cannot turn in work after the teacher has closed submissions (if that option exists), and a grade cannot be set by a student.

### 4.6 Grading and feedback

- Saving a **score** and **comments** for each submission.
- Calculating **overall grades** or totals when the teacher uses grade categories.
- Making grades visible to the student only after the teacher returns the work.

### 4.7 File and attachment handling

Attachments such as documents or videos are usually stored as **files** or as **links to files** in another service, such as a cloud drive. The backend probably stores a **reference** (such as a file ID or URL) rather than putting the whole file in the main database.

### 4.8 Notifications and background jobs

Some tasks do not happen at the moment of a click. They are often handled by **background jobs**, for example:

- Sending an email when an assignment is posted.
- Sending a reminder before a due date.
- Updating calendar entries.

### 4.9 Other supporting processes

| Process | Purpose |
| --- | --- |
| **Input validation** | Reject missing or badly formatted data (for example, an empty assignment title) |
| **Logging and auditing** | Record important events for troubleshooting and security |
| **Search and filtering** | Find classes, posts, or assignments quickly |
| **Integration with other tools** | Connect with a calendar, video meeting tool, or file storage |
| **Rate limiting and security checks** | Protect the system from abuse |

---

## 5. What Information Might Be Stored in Its Database?

A **database** stores the application's data permanently so that it is still available the next time someone signs in. Again, the entities below are a **conceptual model** based on the features of the application, not Google's real schema.

### 5.1 Possible entities and example fields

| Entity (table) | Information it might store | Example fields |
| --- | --- | --- |
| **Users** | Basic account profile information | `user_id`, `name`, `email`, `photo_url` |
| **Courses (classes)** | Details of each class | `course_id`, `name`, `section`, `description`, `room`, `owner_id`, `join_code`, `created_at` |
| **Enrollments / memberships** | Who belongs to which class, and in what role | `course_id`, `user_id`, `role` (teacher / student), `joined_at` |
| **Announcements** | Posts shown in the class stream | `announcement_id`, `course_id`, `author_id`, `text`, `created_at` |
| **Topics** | Labels used to group classwork | `topic_id`, `course_id`, `name` |
| **Coursework (assignments)** | Tasks given to students | `coursework_id`, `course_id`, `title`, `instructions`, `max_points`, `due_date`, `topic_id` |
| **Materials** | Learning resources with no submission | `material_id`, `course_id`, `title`, `description` |
| **Submissions** | A student's work for one assignment | `submission_id`, `coursework_id`, `student_id`, `state`, `turned_in_at`, `grade` |
| **Attachments** | References to files, links, or videos | `attachment_id`, `owner_type`, `owner_id`, `file_reference`, `type` |
| **Comments** | Class or private comments | `comment_id`, `post_id`, `author_id`, `text`, `created_at` |
| **Notifications / settings** | User preferences and alert history | `user_id`, `type`, `is_read`, `email_enabled` |

### 5.2 How the entities relate

```text
Users ──< Enrollments >── Courses
                            │
                            ├──< Announcements ──< Comments
                            ├──< Topics
                            └──< Coursework ──< Submissions >── Users (students)
                                     │
                                     └──< Attachments
```

*(`──<` means "one-to-many": one record on the left can be linked to many on the right.)*

### 5.3 Example of how data is connected

If a student named *Ana* submits *Assignment 1* in the class *IT 301*, the database could hold:

- one **Users** record for Ana,
- one **Courses** record for IT 301,
- one **Enrollments** record linking Ana to IT 301 as a *student*,
- one **Coursework** record for Assignment 1,
- one **Submissions** record linking Ana to Assignment 1 with the state *turned in*, and
- one or more **Attachments** records pointing to her uploaded files.

### 5.4 Why relationships and rules matter

A well-designed database prevents mistakes. For example, a **unique rule** can prevent the same student from being enrolled twice in the same class, and **foreign keys** make sure that a submission always points to a real assignment and a real student.

---

## 6. How Does the Client Communicate with the Server?

The **client** is the user's web browser (or mobile app). The **server** is the computer system that runs the application logic and holds the data. They communicate using **HTTP** or, more commonly today, **HTTPS**.

### 6.1 HTTP and HTTPS

- **HTTP (HyperText Transfer Protocol)** defines how the client sends a **request** and how the server returns a **response**.
- **HTTPS** is HTTP protected by **TLS encryption**. It stops other people on the network from reading or changing the data in transit. This is essential for sign-in details, grades, and student information.

### 6.2 The request–response cycle

```text
┌──────────────┐     1. HTTPS request      ┌──────────────┐
│   Client     │ ────────────────────────▶ │    Server    │
│  (Browser)   │                           │ (App + DB)   │
│              │ ◀──────────────────────── │              │
└──────────────┘     2. HTTPS response     └──────────────┘
```

A request contains:

| Part | Meaning | Example |
| --- | --- | --- |
| **Method** | The kind of action | `GET` (read), `POST` (create), `PUT`/`PATCH` (update), `DELETE` (remove) |
| **URL / path** | The resource being accessed | A class, an assignment, a submission |
| **Headers** | Extra information about the request | Content type, authorization credentials, cookies |
| **Body** | Data sent to the server (for `POST`, `PUT`, `PATCH`) | A comment's text, a form's values |

A response contains:

| Part | Meaning | Example |
| --- | --- | --- |
| **Status code** | Result of the request | `200 OK`, `201 Created`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `500 Server Error` |
| **Headers** | Extra information about the response | Content type, caching rules |
| **Body** | The returned data | HTML, JSON, or a file |

### 6.3 Example: a student turns in an assignment

The following is an **illustrative example** of how such an interaction could work. The URLs and fields are **made up for teaching purposes** and are not Google's actual internal requests.

1. The student clicks **Turn in**.
2. JavaScript in the browser sends a request to the server over HTTPS:

   ```http
   POST /courses/101/assignments/25/submissions/turn-in HTTP/1.1
   Host: classroom.example.com
   Authorization: Bearer <access-token>
   Content-Type: application/json

   { "attachments": ["file-ref-8841"] }
   ```

3. The server **authenticates** the user, **checks** that they are enrolled and own the submission, **validates** the data, and **updates** the database.
4. The server replies:

   ```http
   HTTP/1.1 200 OK
   Content-Type: application/json

   { "status": "turned_in", "turnedInAt": "2026-01-15T09:30:00Z" }
   ```

5. JavaScript receives the response and **updates the page** to show the status *Turned in*, without reloading everything.

### 6.4 Data formats

- **HTML** for page structure.
- **JSON** for data exchanged between the browser's JavaScript and the server.
- **Files** (documents, images, video) for attachments.

### 6.5 Keeping the user signed in

After login, the browser usually stores a **cookie** or **token**. It is sent with each request so the server knows who is asking. The server must verify it every time, because the browser cannot be trusted to decide permissions.

### 6.6 About the publicly documented Classroom API

Google publishes a **Classroom API** for developers. Its documentation describes a **REST-style** interface in which resources such as *courses*, *courseWork*, and *studentSubmissions* are accessed over HTTPS, and it includes actions such as turning in or returning a student submission. This is useful as a real-world example of how a service can expose education data through HTTP, but it is a separate, official developer interface. I am **not** claiming that the Classroom website uses exactly the same requests internally.

### 6.7 Other communication ideas

Applications like this may also use **caching** and **content delivery networks (CDNs)** to load quickly, and **background connections** to receive updates such as new notifications. The exact techniques Google uses are not something I can confirm from the outside.

---

## Summary Table

| Question | Short answer |
| --- | --- |
| **1. What is it?** | A web-based learning tool for managing classes, assignments, and communication |
| **2. Who uses it?** | Teachers, students, co-teachers, administrators, and sometimes guardians |
| **3. Frontend features?** | Class cards, stream, classwork, people, grades, comments, calendar, responsive design (HTML, CSS, JavaScript) |
| **4. Backend processes?** | Authentication, authorization, class management, submission handling, grading, file references, notifications |
| **5. Database information?** | Users, courses, enrollments, announcements, coursework, submissions, attachments, comments |
| **6. Client–server communication?** | HTTP/HTTPS request–response cycle, typically exchanging JSON, with secured sessions or tokens |

---

## Conclusion

Analyzing Google Classroom shows how a familiar web application is made up of well-defined parts working together. The **frontend** gives users a clear way to join classes, view work, and submit assignments. The **backend** enforces rules such as who can see or change what. The **database** keeps the long-term records of users, classes, assignments, and grades. All of these parts communicate through **HTTP/HTTPS requests and responses**.

This analysis also supports the idea behind **three-tier architecture**: separating the presentation, application logic, and data storage makes a system easier to build, secure, and maintain. I will apply the same thinking in the Task Management Web Service architecture diagram in this activity.

Finally, it is worth repeating that the backend and database sections are **conceptual interpretations**. Without access to Google's internal systems, they should be treated as learning exercises and not as facts about how Google Classroom is actually built.
