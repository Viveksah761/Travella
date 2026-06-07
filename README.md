# 🌍 Travella

**Travella** is a full-stack web application that lets families **track their travels**, **record visited countries**, and **share memories together** on an interactive map.

## 🚀 Features

- 👨‍👩‍👧‍👦 Family-based user management
- 📍 Track visited countries per user
- 🗺️ Interactive dashboard map
- 🔐 Authentication (Email/Password + Google OAuth)

## 🔧 Tech Stack

**Frontend:**
- HTML, CSS, JavaScript, EJS Templates

**Backend:**
- Node.js, Express.js

**Database:**
- PostgreSQL

**Authentication:**
- Bcrypt (email-password)
- Google OAuth 2.0 (Passport.js)

## 🗃️ Database Schema (ER Diagram)

![ER Diagram](./er_diagram_travellaDB.png)

🔗 **Live Demo**: [https://travella-jaio.onrender.com](https://travella-jaio.onrender.com)

---

## 🛠️ Local Setup & Configuration

Follow these steps to run the project locally on your machine:

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
Create a `.env` file in the root directory and add the following variables:
```env
# Database Configuration
DB_USER=your_postgres_user
DB_HOST=localhost
DB_FULL=travella
DB_PWD=your_postgres_password
DB_PORT=5432
DB_SSL=false

# Google OAuth Credentials
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_CALLBACK_URL=http://localhost:3000/auth/google/callback
```

### 3. Database Setup
1. Start your local PostgreSQL server.
2. Create a database named `travella`.
3. Import the tables by running the SQL script:
   ```bash
   psql -d travella -f queries.sql
   ```

### 4. Run the Application
```bash
npm start
```
The application will be running on **http://localhost:3000**.



