# DeskNest – Desk Booking Platform.

**Find Your Workspace. Book Your Desk.**

DeskNest is a MERN-stack workspace booking platform designed to make finding and reserving coworking spaces simple and convenient. It provides a centralized platform where members can explore available workspaces, submit booking requests, and track their reservations, while administrators can manage workspace listings and booking requests.

---

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Key Features](#key-features)
- [User Roles](#user-roles)
- [Technology Stack](#technology-stack)
- [Application Architecture](#application-architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [Database Seeding](#database-seeding)
- [Demo Login Credentials]
- [API Documentation](#api-documentation)
- [Application Workflow](#application-workflow)
- [Testing and Validation](#testing-and-validation)
- [Screenshots](#screenshots)
- [AI-Assisted Development – Code0](#ai-assisted-development--code0)
- [Known Limitations](#known-limitations)
- [Future Enhancements](#future-enhancements)
- [Author](#author)

---

## Overview

DeskNest is a full-stack web application that connects people looking for flexible workspaces with available coworking spaces and desks.

The platform provides two primary experiences:

- **Member:** Explore workspaces, view available options, and submit booking requests.
- **Admin:** Manage workspace information and review and process member booking requests.

The application uses React for the frontend, Node.js and Express.js for backend services, and MongoDB for persistent data storage.

## Problem Statement

Finding and booking a suitable coworking space can involve checking multiple locations, comparing workspace options, and contacting providers manually.

DeskNest aims to simplify this process by providing a centralized platform that supports:

- Discovering available workspaces.
- Viewing workspace information.
- Submitting booking requests online.
- Managing reservations through a member interface.
- Handling workspace and booking operations through an administrative interface.

## Key Features

### Member Features

- Member registration and login.
- Secure authentication using JWT.
- Browse available coworking spaces.
- View workspace information.
- Search and filter workspace listings.
- Submit workspace booking requests.
- View booking information and booking status.
- Access a personalized member interface.

### Admin Features

- Secure administrator login.
- Dedicated administrative dashboard.
- Manage workspace listings.
- View booking requests submitted by members.
- Review booking details.
- Process booking requests through administrative actions.
- Manage booking statuses.

### General Features

- MERN-stack application architecture.
- RESTful backend APIs.
- MongoDB database integration.
- Role-based access control.
- Input validation and error handling.
- Swagger API documentation.
- Responsive user interface.
- Consistent Deep Indigo and Lavender visual theme.

*Only retain individual features in this list if they are implemented and working in your final version.*

## User Roles

| Role | Responsibilities |
|---|---|
| Member | Explore workspaces and submit booking requests. |
| Admin | Manage workspace listings and handle booking requests. |

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Frontend tooling | Vite |
| Backend | Node.js |
| Backend framework | Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JSON Web Tokens (JWT) |
| API style | REST API |
| API documentation | Swagger / OpenAPI |
| Development environment | Visual Studio Code |
| Version control | Git and GitHub |

## Application Architecture

DeskNest follows a client-server architecture.

```text
                 DESKNEST APPLICATION
                         |
          +--------------+--------------+
          |                             |
     React Frontend                Express Backend
          |                             |
     User Interface                REST API Routes
          |                             |
     API Requests                Controllers / Logic
          |                             |
          +---------- HTTP ------------+
                                        |
                                 Authentication
                                   & Validation
                                        |
                                  Mongoose ODM
                                        |
                                  MongoDB Database
```

### Architecture Overview

**Frontend**
- Displays the member and admin interfaces.
- Handles user interactions and form submissions.
- Communicates with backend APIs.
- Displays workspace and booking information.

**Backend**
- Provides REST API endpoints.
- Handles authentication and authorization.
- Processes workspace and booking operations.
- Validates requests and returns API responses.

**Database**
- MongoDB stores application data.
- Mongoose provides schema-based data modeling.
- Data is accessed through backend services.

## Project Structure

The application is organized into separate frontend and backend directories.

```text
DeskNest/
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── models/
│   │   ├── seed.js
│   │   ├── app.js
│   │   └── server.js
│   ├── .env
│   └── package.json
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── .env.example
│   └── package.json
│
├── .gitignore
├── docker-compose.yml
├── postman_collection.json
└── README.md
```

*This is a high-level structure based on the project files identified during development. Update it to include the actual subfolders and files present in your final repository.*

## Getting Started

Follow these instructions to run DeskNest locally.

### Prerequisites

Make sure the following tools are installed:

- Node.js
- npm
- MongoDB Atlas account or a local MongoDB instance
- Git
- Visual Studio Code (recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/HarshadaBodkhe/DeskNest.git
```

Navigate into the project directory:

```bash
cd DeskNest
```

### 2. Install Backend Dependencies

```bash
cd backend
npm install
```

### 3. Install Frontend Dependencies

Open another terminal:

```bash
cd frontend
npm install
```

## Environment Configuration

The backend requires environment variables for database connectivity, authentication, and frontend communication.

Create a `.env` file inside the `backend` directory.

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_ACCESS_SECRET=your_access_secret
JWT_REFRESH_SECRET=your_refresh_secret

ACCESS_TOKEN_TTL=15m
REFRESH_TOKEN_TTL_DAYS=7

CLIENT_URL=http://localhost:5173
```

Replace the placeholder values with your own configuration.

**Security Notes**

- Never upload `.env` files to GitHub.
- Never expose database credentials or JWT secrets.
- Use strong, unique secrets.
- Keep `.env.example` files limited to placeholder values.
- Do not commit real access tokens or refresh tokens.

## Running the Application

DeskNest requires the frontend and backend to run separately during local development.

### Start the Backend

From the backend directory:

```bash
node src/server.js
```

The backend connects to MongoDB and starts the API server.

Expected local address:

```text
http://localhost:5000
```

### Start the Frontend

From the frontend directory:

```bash
npm run dev
```

Open the frontend in your browser:

```text
http://localhost:5173
```

Keep both terminal processes running while using the application.

## Database Seeding

DeskNest includes a seed script to populate the database with sample application data.

From the backend directory:

```bash
node src/seed.js
```

The seed script creates sample users and workspace records for local testing.

**Important:** The current seed script clears existing users, spaces, and bookings before inserting sample data. Running it against a database containing important information can permanently remove that data.

Use a dedicated development database and do not run the seed script against production data.

## Demo Login Credentials

After running the database seed script, you can use the following accounts to explore both application roles.

### Admin Account

| Field | Credentials |
|---|---|
| Email | `admin@desknest.com` |
| Password | `admin123` |
| Role | Admin |

### Member Account

| Field | Credentials |
|---|---|
| Email | `member@desknest.com` |
| Password | `member123` |
| Role | Member |

**Important:**
- These are sample development credentials created by the seed script.
- Run the seed script before attempting to log in with these accounts.
- These credentials are intended only for local assessment and demonstration.
- Never use these default passwords in a production environment.
- Do not use these accounts to store real personal information.

## API Documentation

DeskNest provides interactive API documentation through Swagger.

Once the backend is running, open:

**http://localhost:5000/api/docs**

Swagger provides an interface for exploring and testing the documented API endpoints.

API requests involving protected operations require valid authentication credentials.

## Application Workflow

### Member Workflow

1. Register or log in.
2. Browse available workspaces.
3. Explore workspace details.
4. Select a suitable workspace.
5. Submit a booking request.
6. View the booking information and its status.

### Admin Workflow

1. Log in using administrator credentials.
2. Open the admin dashboard.
3. Review workspace information.
4. View submitted booking requests.
5. Review booking details.
6. Process requests and update their status.

## Testing and Validation

The following workflows should be checked before final submission.

| Test Area | What to Verify |
|---|---|
| Authentication | Registration and login work correctly. |
| Authorization | Protected endpoints reject unauthenticated requests. |
| Role access | Members and administrators receive the appropriate access. |
| Workspace listing | Available workspace records are displayed. |
| Search and filters | Workspace results respond correctly to selected filters. |
| Booking | A member can submit a booking request. |
| Booking persistence | Submitted requests are stored in MongoDB. |
| Admin operations | Administrators can view and process booking requests. |
| API validation | Invalid requests return appropriate errors. |
| API documentation | Swagger loads and documented endpoints can be tested. |

Record the actual test results before submission. Do not mark a test as passed unless you have run it and verified the result.

## Screenshots

Add screenshots of your actual working application to a folder named `screenshots` in the project root.

Suggested screenshots:

```text
screenshots/
├── member-dashboard.png
├── workspace-listing.png
├── booking-interface.png
├── member-bookings.png
└── admin-dashboard.png
```

Then display them in this section:

### Member Dashboard

![DeskNest Member Dashboard](screenshots/member-dashboard.png)

### Workspace Listing

![DeskNest Workspace Listing](screenshots/workspace-listing.png)

### Booking Interface

![DeskNest Booking Interface](screenshots/booking-interface.png)

### Admin Dashboard

![DeskNest Admin Dashboard](screenshots/admin-dashboard.png)

Replace these placeholders with real screenshots. Remove any screenshot entry for a screen that is not implemented.

## AI-Assisted Development – Code0

Code0 was selected as an AI-assisted development tool for the DeskNest assessment.

The purpose of using an AI coding assistant is to support development activities such as understanding application architecture, reviewing implementation decisions, identifying potential issues, and improving code quality.

Document only activities that were actually performed using Code0.

| Development Activity | AI Assistance | Independent Verification |
|---|---|---|
| Architecture review | Recommended maintaining separation between frontend, backend, configuration, models, and API logic. Suggested keeping responsibilities modular to improve maintainability and debugging. | Reviewed the project folder structure and checked that frontend and backend responsibilities were separated. |
| Backend review | Recommended validating incoming booking data, handling missing or invalid inputs, using consistent API error responses, and protecting administrative endpoints with authentication and authorization. | Checked the booking API using Swagger and verified booking retrieval with an authorized request. |
| Database review | Recommended using appropriate Mongoose schemas, required-field validation, references between users and bookings, and consistent data handling. | Confirmed MongoDB connectivity, reviewed seeded records, and verified that a submitted booking was stored in the database. |
| Frontend review | Recommended maintaining clear separation between reusable React components, API communication, authentication state, and user-facing loading or error messages. | Ran the frontend locally and tested the member booking workflow through the browser. |
| Testing and debugging | Recommended testing successful and unsuccessful login attempts, booking submission, booking history, protected API access, and administrator booking management. | Tested the local application and checked the booking submission and administrator API workflow. |


## Known Limitations

Document any limitations that remain in the submitted version.

Examples to consider, only if applicable:

- No integrated payment gateway.
- No real-time booking notifications.
- No automated email confirmations.
- No production deployment.
- Limited automated test coverage.

Do not list a limitation as unresolved if you have already implemented and tested the corresponding feature.

## Future Enhancements

Potential improvements for future versions include:

- Online payment integration.
- Real-time booking status notifications.
- Email confirmations and reminders.
- Advanced workspace availability management.
- Calendar-based booking interface.
- User reviews and workspace ratings.
- Automated testing and CI/CD integration.
- Production deployment and monitoring.


## Author

**DeskNest –  Desk Booking Platform**

Developed by: **Harshada Bodkhe**

GitHub: [HarshadaBodkhe](https://github.com/HarshadaBodkhe)

Project Repository: [DeskNest](https://github.com/HarshadaBodkhe/DeskNest)

---

*DeskNest – Find Your Workspace. Book Your Desk.*
