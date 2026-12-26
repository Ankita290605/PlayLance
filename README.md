
# 🚀 PlayLance — Freelance Auction & Bidding Marketplace

## 📌 1. Project Overview

**PlayLance** is a full-stack freelance marketplace that connects clients with freelancers through a competitive auction and bidding system.

Unlike traditional freelancing platforms, PlayLance allows clients to publish projects using reverse auctions, sealed bidding, or fixed-price listings. Freelancers can compete for projects, revise their bids, communicate with clients, and receive payments through an escrow-based workflow.

The platform aims to make freelance hiring more competitive, transparent, efficient, and secure.

## ✨ 2. Features and Functionality

### Client Features

- Create and manage freelance projects.
- Choose between multiple auction types.
- Review and compare freelancer proposals.
- Award contracts to suitable freelancers.
- Fund escrow and release payments upon work completion.
- Communicate directly with freelancers.
- Provide project ratings and reviews.
- Monitor projects through a dedicated dashboard.

### Freelancer Features

- Discover and filter available projects.
- Submit, revise, and lower bids.
- Participate in competitive auctions.
- View auction leaderboards and countdown timers.
- Receive outbid and auction award notifications.
- Communicate directly with clients.
- Track awarded projects and payments.

### Auction System

| Auction Type | Description |
|---|---|
| Reverse Auction | Freelancers compete by lowering their bids. |
| Sealed Bid | Competitor bid amounts remain private until the contract is awarded. |
| Fixed Price | Clients publish standard projects and receive proposals. |

Additional auction functionality:

- Live auction countdown timers.
- Anti-sniping deadline extensions.
- Bid revision and history tracking.
- One-click bid undercut helpers.
- Ending-soon alerts.
- Automatic outbid notifications.

### Escrow and Payment System

PlayLance supports two payment modes:

- **Local Escrow:** Simulates the complete payment workflow without requiring an external payment gateway.
- **Stripe Checkout:** Optional payment gateway integration when Stripe credentials are configured.

Payment workflow:

```mermaid
flowchart LR
    A[Award Contract] --> B[Fund Escrow]
    B --> C[Freelancer Completes Work]
    C --> D[Client Confirms Completion]
    D --> E[Release Escrow]
```

Local escrow is intended for development and demonstration purposes and does not transfer real money.

### Additional Features

- JWT-based authentication.
- Role-based dashboards.
- Direct messaging.
- Five-star rating and review system.
- In-app notifications.
- Responsive user interface.
- Dark and light themes.

## 🛠️ 3. Technologies Used

| Category | Technologies |
|---|---|
| Frontend | React 18, Vite |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, BcryptJS |
| API Communication | REST APIs, Axios |
| Routing | React Router v6 |
| Icons | Lucide React |
| UI Notifications | React Hot Toast |
| Payments | Local Escrow, Stripe Checkout |
| Development Environment | npm, Docker, Git, GitHub |

## 🏗️ 4. Application Architecture

PlayLance follows a client-server architecture using the MERN stack, with separate frontend, backend, and database layers.

```mermaid
flowchart TD
    A[Client] --> C[React Frontend]
    B[Freelancer] --> C

    C -->|REST API / Axios| D[Node.js + Express Backend]

    D --> E[Authentication and Authorization]
    D --> F[Project and Auction Management]
    D --> G[Bidding Management]
    D --> H[Payment and Escrow Management]
    D --> I[Messaging and Notifications]
    D --> J[Reviews and Dashboards]

    E --> K[(MongoDB)]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K

    H --> L[Local Escrow]
    H --> M[Optional Stripe Checkout]
```

### Architecture Layers

- **Presentation Layer:** React-based interface for clients and freelancers.
- **API Layer:** Express.js REST APIs for communication between frontend and backend.
- **Business Logic Layer:** Handles auctions, bidding, contract awards, escrow, messaging, and notifications.
- **Data Layer:** MongoDB with Mongoose for data storage and management.
- **Security Layer:** JWT authentication, password hashing, and role-based access.

### Project Structure

```text
PlayLance/
├── client/              # React frontend
├── server/              # Express backend
├── package.json         # Root development scripts
└── README.md            # Project documentation
```

### Application Workflow

1. A client registers and creates a project auction.
2. Freelancers discover the project and submit bids.
3. Freelancers compete or submit private proposals depending on the auction type.
4. The client reviews bids and awards the contract.
5. The client funds escrow.
6. The freelancer completes the assigned work.
7. The client confirms completion and releases escrow.
8. Users can submit project reviews.

## ⚙️ 5. Setup and Installation

### Prerequisites

Ensure the following are installed:

- Node.js v18 or above
- npm v9 or above
- MongoDB (Atlas, local installation, or Docker)
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/Ankita290605/PlayLance.git
cd PlayLance
```

### Step 2: Install Dependencies

```bash
npm run install:all
```

This installs the required dependencies for both frontend and backend.

### Step 3: Configure the Database

Use MongoDB Atlas, a local MongoDB installation, or Docker.

For Docker-based setup:

```bash
docker compose up -d
```

### Step 4: Configure Environment Variables

Create a `.env` file inside the `server` directory.

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/playlance
JWT_SECRET=your_local_development_secret
CLIENT_URL=http://localhost:5173
PAYMENT_MODE=local
NODE_ENV=development
```

For optional Stripe integration, configure the Stripe secret key and the payment mode required by the application.

```env
STRIPE_SECRET_KEY=your_stripe_secret_key
```

Create a `.env` file inside the `client` directory.

```env
VITE_API_URL=http://localhost:5000/api
```

Never commit actual credentials or `.env` files to the public repository.

### Step 5: Seed Demo Data

```bash
npm run seed
```

This populates the database with demo users, projects, and auctions.

**Note:** The seed command resets demo data. Use it only with a development database.

## 🚀 6. Running the Application

From the project root, execute:

```bash
npm run dev
```

Both frontend and backend servers will start concurrently.

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:5000/api |

### Demo Accounts

All seeded demo accounts use the password `password123`.

| Role | Name | Email |
|---|---|---|
| Client | Alex Morgan | client@playlance.dev |
| Client | Priya Nair | priya@playlance.dev |
| Freelancer | Liam Chen | freelancer1@playlance.dev |
| Freelancer | Sofia Rodriguez | freelancer2@playlance.dev |
| Freelancer | Marcus Vance | freelancer3@playlance.dev |

These credentials are intended exclusively for local demonstration.

### Main API Endpoints

| Endpoint | Functionality |
|---|---|
| `/api/auth` | Authentication and user management |
| `/api/projects` | Project and auction management |
| `/api/projects/:projectId/bids` | Auction bid leaderboard |
| `/api/applications` | Bid submission, revision, and contract awards |
| `/api/payments` | Escrow and payment management |
| `/api/messages` | Conversations and messaging |
| `/api/reviews` | Project ratings and feedback |
| `/api/notifications` | Auction and payment notifications |
| `/api/dashboard` | Role-specific dashboard metrics |

### Available Scripts

| Command | Description |
|---|---|
| `npm run install:all` | Install frontend and backend dependencies |
| `npm run seed` | Reset and populate demo data |
| `npm run dev` | Start frontend and backend servers |


## 🤖 7. AI Development Experience — Code0

PlayLance was initially developed independently using the MERN stack.

Code0 is planned for the final development and refinement stage to assist with code review, debugging, validation, maintainability, and documentation.

The objective is to use AI-assisted development to improve existing functionality while maintaining control over architectural decisions, business logic, and implementation quality.

AI-generated suggestions will be reviewed and tested before being incorporated into the application.

## 🧠 8. Specific Code0 Development Tasks

The following tasks have been identified for Code0-assisted development.

### Task 1: Auction and Bidding Logic Review

Use Code0 to review the auction implementation, including reverse auctions, bid revisions, minimum bid validation, expired auctions, and anti-sniping extensions.

### Task 2: Escrow Workflow Validation

Use Code0 to review the local escrow workflow and identify invalid payment state transitions, duplicate funding attempts, and unauthorized payment release scenarios.

### Task 3: Authentication and API Security Review

Use Code0 to analyze JWT authentication, role-based authorization, request validation, and protected API endpoints.

### Task 4: Frontend Component Optimization

Use Code0 to identify opportunities to improve React component reusability, loading states, form validation, error handling, and responsive layouts.

### Task 5: API Testing and Documentation

Use Code0 to generate API test scenarios, identify edge cases, improve setup instructions, and refine technical documentation.

## 🎯 Project Objectives

- Simplify freelance hiring through competitive bidding.
- Improve transparency between clients and freelancers.
- Provide a structured contract and payment workflow.
- Demonstrate practical full-stack development using the MERN stack.
- Explore AI-assisted software development through Code0.

---

**PlayLance — Where Talent Meets Opportunity.**
