# 🚀 MarketPulse
### AI-Powered B2B Sales & Marketing Intelligence Platform

**MarketPulse** is a full-stack B2B sales and marketing intelligence platform designed to help businesses identify potential customers, track their activities, understand buying intent, and prioritize sales opportunities.

Inspired by modern Account-Based Marketing (ABM) platforms like Demandbase, MarketPulse aims to bring company management, lead tracking, marketing campaigns, and business analytics together in one centralized application.

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Problem Statement](#-problem-statement)
- [Project Objectives](#-project-objectives)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [User Roles](#-user-roles)
- [Application Modules](#-application-modules)
- [System Architecture](#-system-architecture)
- [Database Collections](#-database-collections)
- [Installation and Setup](#-installation-and-setup)
- [Future Enhancements](#-future-enhancements)
- [Development Roadmap](#-development-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## 📖 About the Project

In traditional B2B sales processes, businesses often approach many potential customers without knowing which companies are genuinely interested in their products or services.

This leads to inefficient marketing campaigns, wasted sales efforts, and missed business opportunities.

MarketPulse addresses this problem by providing a centralized platform where businesses can:

- Maintain information about potential customer companies.
- Manage contacts and sales leads.
- Track customer activities and interactions.
- Identify companies showing interest in their products.
- Calculate buying intent scores.
- Prioritize high-potential companies.
- Manage marketing campaigns.
- Monitor sales performance through analytics dashboards.

**Example Scenario:**

A company selling Jewellery ERP software wants to identify jewellery manufacturers, wholesalers, and retailers who are interested in purchasing its product.

MarketPulse helps the company track their activities, calculate their buying intent, and identify the most promising sales opportunities.

---

## 🎯 Problem Statement

Businesses face several challenges when managing B2B sales and marketing:

1. No centralized database of potential customer companies.
2. Difficulty tracking customer interests and activities.
3. Lack of information about which companies are likely to purchase.
4. Difficulty prioritizing sales leads.
5. Inefficient marketing audience selection.
6. Lack of centralized sales and marketing analytics.

MarketPulse aims to solve these challenges through an integrated business intelligence platform.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🔐 Authentication | Secure login, registration and JWT authentication |
| 🏢 Company Management | Add, update, delete and search company records |
| 👥 Contact Management | Manage people associated with companies |
| 📊 Lead Management | Track leads through different sales stages |
| 🌐 Activity Tracking | Monitor website visits and customer interactions |
| 🎯 Intent Scoring | Calculate buying interest using activity-based scores |
| 📢 Campaign Management | Create campaigns and target relevant companies |
| 📈 Analytics Dashboard | Monitor sales and marketing performance |
| ✅ Task Management | Schedule follow-ups and manage tasks |
| 🔔 Notifications | Receive updates about important business activities |
| 🤖 AI Extensions | Optional AI-powered summaries and sales assistance |

---

## 🛠️ Technology Stack

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3
- Tailwind CSS / Bootstrap
- React Router
- Axios / Fetch API
- Recharts / Chart.js

### Backend
- Node.js
- Express.js
- RESTful APIs
- JWT Authentication
- bcrypt
- Mongoose

### Database
- MongoDB
- MongoDB Atlas

### Development Tools
- Git and GitHub
- Postman
- Socket.IO
- Multer

---

## 👤 User Roles

MarketPulse supports multiple user roles with role-based access control.

| Role | Responsibilities |
|---|---|
| Admin | Manage users, roles, companies and system settings |
| Sales Manager | Assign leads, manage representatives and monitor sales |
| Sales Representative | Manage assigned leads, interactions and follow-ups |
| Marketing Manager | Create campaigns, select target audiences and monitor performance |

---

## 📦 Application Modules

### 1. Authentication and User Management
- User registration and login.
- JWT-based authentication.
- Password hashing.
- Protected routes.
- Role-based authorization.

### 2. Company and Account Management
- Add and manage companies.
- Search, filter and sort company records.
- Track industry, location, revenue and company size.
- Monitor company buying intent scores.

### 3. Contact and Lead Management
- Manage company contacts.
- Create and assign leads.
- Update lead status.
- Schedule follow-ups.
- Track lead conversion.

**Lead Stages:**

`New → Contacted → Qualified → Proposal → Negotiation → Converted / Lost`

### 4. Website Activity Tracking
Track activities performed by potential customers on a demonstration business website.

Examples:
- Homepage visits.
- Product page visits.
- Pricing page visits.
- Brochure downloads.
- Contact form submissions.
- Repeated website visits.

### 5. Buying Intent Scoring Engine

MarketPulse uses activity-based scoring to estimate how interested a company is in a product or service.

| Activity | Score |
|---|---:|
| Homepage Visit | +5 |
| Product Page Visit | +10 |
| Pricing Page Visit | +20 |
| Brochure Download | +15 |
| Contact Form Submission | +30 |
| Repeated Website Visits | +10 |

**Intent Classification:**

| Score | Intent Level |
|---|---|
| 0–39 | Low Intent |
| 40–69 | Medium Intent |
| 70–100 | High Intent |

The final score is normalized to a maximum of 100.

### 6. Marketing Campaign Management
- Create and manage campaigns.
- Define target audiences.
- Select companies based on industry, location and intent score.
- Monitor campaign performance.
- Track enquiries and conversions.

### 7. Analytics Dashboard
Display important business metrics:

- Total companies.
- Total contacts.
- Total leads.
- High-intent accounts.
- Active campaigns.
- Converted leads.
- Conversion rate.
- Revenue pipeline.

### 8. Task Management and Notifications
- Create and assign tasks.
- Schedule follow-ups.
- Track pending and completed tasks.
- Generate notifications for important business events.
- Support real-time notifications using Socket.IO.

---

## 🏗️ System Architecture

MarketPulse follows the MERN stack architecture.

```text
              USER
                |
                v
       REACT FRONTEND
                |
                v
        EXPRESS REST APIs
                |
                v
          NODE.JS
                |
        ----------------
        |              |
        v              v
     MONGODB       BUSINESS LOGIC
        |              |
        ----------------
                |
                v
       DASHBOARD & ANALYTICS
```

---

## 🗄️ Database Collections

The application uses MongoDB with the following collections:

| Collection | Purpose |
|---|---|
| Users | Application users and roles |
| Companies | Target business accounts |
| Contacts | People associated with companies |
| Leads | Potential sales opportunities |
| Activities | Website activity records |
| Campaigns | Marketing campaigns |
| CampaignAccounts | Companies associated with campaigns |
| Tasks | Follow-up tasks |
| Notifications | User notifications |

---

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- [Node.js](https://nodejs.org/)
- [MongoDB](https://www.mongodb.com/)
- [Git](https://git-scm.com/)
- A code editor such as Visual Studio Code.

### 1. Clone the Repository

```bash
git clone https://github.com/anurag07rock/AI.git
```

```bash
cd AI
```

### 2. Set Up the Backend

Navigate to the backend directory:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file in the backend directory and configure the required environment variables:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

### 3. Set Up the Frontend

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

### 4. Run the Application

Start the backend using the start script configured in its `package.json`:

```bash
npm run dev
```

Start the frontend using the start script configured in its `package.json`:

```bash
npm run dev
```

**Note:** Adjust directory names, environment variables and start commands according to the actual project structure.

---

## 🚀 Future Enhancements

The following are optional advanced extensions:

- AI-powered company activity summaries.
- AI sales assistant for lead recommendations.
- Natural language company search.
- Advanced buying intent prediction.
- AI-powered marketing campaign generator.

---

## 🗺️ Development Roadmap

- [ ] Requirement analysis and UI planning.
- [ ] Database design and ER diagram.
- [ ] React frontend development.
- [ ] Express and Node.js backend development.
- [ ] Authentication and authorization.
- [ ] Company and contact management.
- [ ] Lead management.
- [ ] Website activity tracking.
- [ ] Buying intent scoring engine.
- [ ] Marketing campaign management.
- [ ] Analytics dashboard.
- [ ] Task management and notifications.
- [ ] Testing and deployment.

---

## 🤝 Contributing

Contributions, suggestions and improvements are welcome.

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Open a Pull Request.

---

## 🔒 Security

- Never upload passwords, API keys or database credentials to GitHub.
- Store sensitive information in environment variables.
- Use `.gitignore` to exclude `.env` files.
- Validate user input on the backend.
- Protect APIs using authentication and authorization.

---

## 📄 License

This project is developed for educational purposes as a full-stack web development project.

---

## 👨‍💻 Project Information

**Project Name:** MarketPulse

**Category:** Full-Stack Web Development

**Architecture:** MERN Stack

**Project Type:** B2B SaaS Application

**Inspired By:** Demandbase

---

### Build. Analyze. Prioritize. Convert. 🚀
