# 🚀 Dynamic Portfolio

A full-stack **Dynamic Portfolio Web Application** that allows portfolio content to be managed through a dedicated backend and admin dashboard. Instead of manually changing the portfolio source code whenever information needs to be updated, administrators can manage sections such as personal information, skills, projects, CV, SEO details, footer information, and social links through API-driven functionality.

The project follows a modern **React + Node.js + Express + MongoDB** architecture with separate frontend and backend applications.

---

## 📌 Project Overview

A traditional portfolio website usually requires editing HTML, CSS, or JavaScript whenever the owner wants to update projects, skills, contact information, or other content.

This project provides a more flexible solution by separating the **portfolio presentation layer** from the **content management layer**.

The application consists of:

* A React-based frontend for displaying portfolio information
* A Node.js and Express backend for APIs
* MongoDB for storing portfolio data
* Admin authentication using JWT
* File upload support for images and CV documents
* API-based management of portfolio sections
* SEO management for different pages
* Contact form functionality

This makes the portfolio easier to maintain and update.

---

# ✨ Key Features

## 🏠 Dynamic Home Section

The home section can display and manage:

* Personal logo
* Display name
* Main professional roles
* Personal description
* Client statistics
* Rating information
* Custom statistics
* Featured projects
* Footer information

The backend provides an API for retrieving and updating home-page information.

---

## 👤 About Section

The portfolio includes an editable About section containing:

* About title
* About description
* Skills/highlights
* About-section slides
* Slide images
* Slide descriptions

Administrators can add, edit, and delete About-section slides through the backend APIs.

---

## 💻 Projects Management

Projects can be dynamically managed instead of being hard-coded.

Each project can contain:

* Project title
* Short description
* Detailed description
* Project image
* Live project URL
* Technologies used
* Project status
* Display order
* Featured status

Supported project states include options such as:

* Completed
* In Progress
* Planning
* Prototype
* Launched
* Achievement
* Archived

Projects can also be edited or deleted through the API.

---

## 🛠️ Skills Management

The application supports dynamic skill management.

Each skill can contain:

* Skill category
* Skill name
* Skill level

For example:

```text
Frontend Development
    React
    JavaScript

Backend Development
    Node.js
    Python

Database
    MongoDB
```

Skills can be added, updated, and deleted through the backend APIs.

---

## 📄 CV Management

The application provides CV management functionality.

Administrators can:

* Upload a CV in PDF format
* Retrieve CV information
* Delete an existing CV

The backend supports multipart file uploads for CV management.

---

## 🔐 Admin Authentication

The backend includes an authentication system for protecting administrative operations.

The authentication flow includes:

1. Admin login
2. Credential verification
3. JWT-based authentication
4. Protected administrative APIs
5. JWT verification
6. Admin logout

The API documentation defines login, logout, and JWT verification endpoints.

Passwords are handled using **bcrypt**, while authentication tokens are handled using **JSON Web Tokens (JWT)**.

---

## 🔎 SEO Management

SEO information can be managed dynamically for different portfolio pages.

The system supports SEO data such as:

* Page title
* Description
* Keywords
* Social media title
* Social media description
* Social image
* Page URL
* Twitter metadata

SEO information can be configured for pages such as:

* Home
* Projects
* Skills
* CV
* Contact

This allows portfolio content and metadata to be managed from the backend rather than manually modifying every page.

---

## 🔗 Social Links

The portfolio supports multiple social platforms.

Administrators can add, edit, or delete social links such as:

* GitHub
* LinkedIn
* Instagram
* Facebook
* YouTube
* Twitter
* WhatsApp
* Discord
* Behance
* Dribbble
* Email
* Website

The backend provides dedicated APIs for managing these links.

---

## 📩 Contact Form

Visitors can send messages through the portfolio contact section.

The contact API accepts:

* Full name
* Email address
* Subject
* Message

The backend also includes validation and rate-limiting behavior for contact requests.

---

# 🧩 Technologies Used

| Technology      | Purpose                             |
| --------------- | ----------------------------------- |
| React           | Frontend user interface             |
| JavaScript      | Application logic                   |
| Vite            | Frontend development and build tool |
| Tailwind CSS    | Styling                             |
| Radix UI        | UI components                       |
| Framer Motion   | Animations                          |
| React Router    | Client-side routing                 |
| Axios           | API communication                   |
| React Hook Form | Form handling                       |
| Zod             | Validation                          |
| Recharts        | Data visualization                  |
| Node.js         | Backend runtime                     |
| Express.js      | REST API development                |
| MongoDB         | Database                            |
| Mongoose        | MongoDB object modeling             |
| JWT             | Authentication                      |
| bcrypt          | Password hashing                    |
| Multer          | File uploads                        |
| CORS            | Cross-origin communication          |
| Resend          | Email functionality                 |
| Joi             | Backend validation                  |

The frontend dependencies include React, Vite, Axios, React Router, Framer Motion, Tailwind CSS and several UI/form libraries, while the backend uses Express, Mongoose, JWT, bcrypt, Multer and related server-side packages.

---

# 📁 Project Structure

```text
Dynamic_portfolio/
│
├── client/
│   ├── public/
│   │
│   ├── src/
│   │   ├── components/
│   │   ├── config/
│   │   ├── hooks/
│   │   ├── lib/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── main.jsx
│   │   ├── LazyLoding.css
│   │   └── simple-server.js
│   │
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   └── ...
│
├── server/
│   ├── EmailTemplate/
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routers/
│   ├── uploads/
│   ├── create-admin.js
│   ├── index.js
│   ├── setup.js
│   └── package.json
│
├── API.md
├── package.json
├── package-lock.json
└── .gitignore
```

The repository is organized into separate **client** and **server** applications, with backend controllers, middleware, models and routers separated into their own directories.

---

# 🔄 System Workflow

```text
                ┌─────────────────────┐
                │      Visitor        │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │   React Frontend    │
                │      Client         │
                └──────────┬──────────┘
                           │
                     API Requests
                           │
                           ▼
                ┌─────────────────────┐
                │  Node + Express     │
                │      Server         │
                └──────────┬──────────┘
                           │
             ┌─────────────┼─────────────┐
             ▼             ▼             ▼
        MongoDB       File Storage    Email Service
             │
             ▼
       Portfolio Data
```

The frontend communicates with backend APIs to retrieve portfolio content, while administrative operations update the stored information.

---

# 🔑 Admin Management Workflow

The administrator can manage portfolio content through authenticated backend operations.

### Step 1 — Admin Login

The administrator provides login credentials.

### Step 2 — Authentication

The server validates the credentials and provides an authentication token.

### Step 3 — Token Verification

Protected operations verify whether the JWT is valid.

### Step 4 — Manage Content

The administrator can manage:

* Home information
* About information
* Projects
* Skills
* CV
* SEO
* Footer
* Social links

### Step 5 — Database Update

Changes are stored in the backend database.

### Step 6 — Portfolio Update

The frontend retrieves the updated information through APIs and displays it.

---

# 🗄️ Database and Backend Architecture

The backend uses **MongoDB with Mongoose** for data management.

The server is divided into different layers:

```text
Client
   │
   ▼
Routes
   │
   ▼
Middleware
   │
   ▼
Controllers
   │
   ▼
Models
   │
   ▼
MongoDB
```

This separation helps keep API routing, authentication, business logic, and database operations organized.

---

# 🌐 API Structure

The project includes dedicated API documentation in `API.md`.

Some important API areas include:

### Public APIs

```text
GET /api/home/main/data
GET /api/show/projects
GET /api/show/skills
GET /api/show/cv
GET /api/seo/:page
GET /api/seo/static
```

### Authentication

```text
POST /auth/admin
POST /auth/logout
GET /api/verify/jwt
```

### Projects

```text
POST   /api/projects/add/project
PUT    /api/projects/edit/:id
DELETE /api/projects/delete/:id
```

### Skills

```text
POST   /api/skills/add/skill
PUT    /api/skills/edit/skill/:id
DELETE /api/skills/delete/skill/:id
```

### CV

```text
POST   /api/cv/add/
DELETE /api/cv/delete/:id
```

### Contact

```text
POST /api/contact
```

These endpoints are documented in the repository's API specification.

---

# 🖥️ Frontend Architecture

The frontend is built using React and Vite.

The source code is organized around:

* Components
* Hooks
* Configuration
* Utility libraries
* Application entry point
* Styling
* Client-side server support

The project also uses React Router, Framer Motion, Tailwind CSS, Radix UI components and form/validation libraries to build the interface.

---

# 🔒 Security Features

The backend includes several security-related mechanisms:

* JWT authentication
* Password hashing using bcrypt
* Authentication cookies
* Protected admin APIs
* Input validation
* CORS configuration
* Rate limiting
* File upload validation

The backend dependencies and API documentation show support for JWT, bcrypt, Joi, CORS, Multer and rate-limiter-flexible.

---

# 📦 Installation and Setup

## 1. Clone the Repository

```bash
git clone https://github.com/Amala0402/Dynamic_portfolio.git
cd Dynamic_portfolio
```

## 2. Install Dependencies

The root project provides an installation script for installing dependencies for the main project, client and server.

```bash
npm run install-pack
```

The root `package.json` defines this installation workflow.

## 3. Configure Environment Variables

Create the required environment configuration for the server.

Typical configuration may include values for:

```env
PORT=
MONGODB_URI=
JWT_SECRET=
```

Additional environment variables may be required depending on the configured email and file-storage services.

> Do not commit real passwords, API keys, database credentials, or JWT secrets to GitHub.

## 4. Start the Application

From the root directory:

```bash
npm start
```

The root project is configured to start the backend and frontend together.

---

# 🏗️ Build for Production

To build the frontend:

```bash
npm run build
```

The root build command invokes the Vite production build for the client.

---

# 🎯 Project Objectives

The main objectives of this project are:

* Build a professional portfolio platform
* Separate frontend and backend responsibilities
* Store portfolio information dynamically
* Reduce the need for manual code changes
* Provide administrator-controlled content management
* Implement secure admin authentication
* Support project and skill management
* Provide CV upload functionality
* Improve portfolio SEO management
* Provide a visitor contact mechanism

---

# 🌟 Project Highlights

* ✅ Full-stack portfolio application
* ✅ React frontend
* ✅ Node.js and Express backend
* ✅ MongoDB database
* ✅ JWT-based admin authentication
* ✅ Password hashing with bcrypt
* ✅ Dynamic project management
* ✅ Dynamic skills management
* ✅ CV upload and management
* ✅ SEO management
* ✅ Social-media management
* ✅ Contact form API
* ✅ File upload support
* ✅ API documentation
* ✅ Modular backend architecture
* ✅ Modern UI libraries and animations

---

# 🔮 Future Improvements

Possible improvements for future versions include:

* Multiple administrator accounts
* Role-based access control
* Portfolio analytics dashboard
* Visitor statistics
* Improved image optimization
* Cloud-based file storage
* Automated deployment pipeline
* Advanced SEO analytics
* Project search and filtering
* More portfolio themes
* Better admin dashboard customization
* Automated backup and recovery

---

# 📚 Learning Outcomes

This project provides practical experience with:

* Full-stack web development
* React application development
* REST API development
* MongoDB database integration
* Express.js backend architecture
* Authentication and authorization
* JWT implementation
* Password security
* File uploads
* API validation
* Frontend routing
* Form handling
* SEO management
* Modular software architecture
* Client-server communication

---

# 👩‍💻 Author

**Amala**

B.Tech Computer Science Engineering Student

GitHub:
https://github.com/Amala0402

---

# ⭐ Conclusion

**Dynamic Portfolio** is a full-stack portfolio management system designed to make personal portfolio websites easier to maintain and update.

By combining a React frontend with a Node.js/Express backend and MongoDB database, the application provides a structured way to manage personal information, projects, skills, CV documents, SEO data, social links, and contact requests.

The project demonstrates practical knowledge of **frontend development, backend development, database management, authentication, API design, file handling, and full-stack application architecture**.
