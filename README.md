# Full-Stack Command Tracker Application

An enterprise-grade, responsive task and operations command ledger built for tracking, managing, and auditing commands/tasks issued within an organization in real time. This application is structured and documented to serve as a high-quality college internship project presentation.

---

## 🌟 Technology Stack

- **Frontend**: React (Vite) + Tailwind CSS (v3) + ChartJS / Lucide Icons
- **Backend**: Java Spring Boot + Spring Security (JWT) + Spring Data JPA (Hibernate)
- **Database**: 
  - **MySQL** (Default configuration ready for production)
  - **H2 In-Memory Database** (Configured as zero-setup fallback for quick demonstration)
- **Build Tool**: Maven (Backend) & npm (Frontend)
- **APIs**: Stateless REST API structure with Axios interceptor authentication

---

## 🛠️ Key Features

1. **JWT Authorization Stack**:
   - Secure sign-up, sign-in, and sign-out.
   - Role-Based Access Controls (RBAC): `Admin` and `Employee` permissions.
   - Automatic session invalidation (401 response interceptor redirects user to login).
2. **Interactive Metrics Dashboard**:
   - High-level KPIs: Total, Pending, Completed, and Overdue task counts.
   - Status progression doughnut chart (`react-chartjs-2`).
   - Priority allocation bar chart.
   - Action audit log widget showing latest changes.
3. **Task & Command Ledger**:
   - Advanced filters: title/description search, status filter, priority filter, and assignee filter.
   - Client-side sorting toggle by completion deadline.
   - Inline status updates (restricted by owner/role privileges).
   - CRUD management panel for administrators (create, edit, delete).
4. **Platform User Directory**:
   - Profile completion records list.
   - Admin account deletion tool with safety self-delete blocks.
5. **My Profile Dashboard**:
   - Editable metadata profile settings.
   - High-security password replacement validation matching.
6. **Telemetry & Ledger Reports**:
   - Task completion rate percentages.
   - Live browser-side **CSV spreadsheet export** of command lists.
   - Styled print CSS layout for direct **PDF exports** via native printing (`Ctrl + P`).
7. **Live Security Audit & Logs**:
   - Audit trail tracking all system mutations (registrations, task creation, status updates).
   - Log listings filtered automatically based on roles.
8. **Live Notifications Dropdown**:
   - Navigation bell showing unread alert counters.
   - Dynamic polling (every 30s) alerting employees to newly assigned tasks.

---

## 🚀 Presentation Accounts & Credentials

To enable quick evaluation and college grading reviews, the database is auto-seeded with the following mock accounts upon start:

| Role | Username | Password | Email Address | Assigned Privileges |
| :--- | :--- | :--- | :--- | :--- |
| **Administrator** | `admin` | `admin123` | `admin@tracker.com` | Full task creation, edits, user deletions, and system logs |
| **Employee** | `employee` | `employee123` | `employee@tracker.com` | View assigned commands, update statuses inline, and self logs |

---

## 💾 Database Configuration

The application supports dual database profiles configured inside [backend/src/main/resources/application.properties](file:///c:/Users/Abhishek%20Gowda%20B%20R/OneDrive/Desktop/KODNEST/kodnest%20intern/kodnest%20project%20internship/backend/src/main/resources/application.properties):

### Option 1: Zero-Setup In-Memory H2 Database (Recommended for Quick Demos)
No database installations are required. The system runs on H2 by default.
- Access the H2 console at: `http://localhost:8080/h2-console`
- **JDBC URL**: `jdbc:h2:mem:commanddb`
- **Username**: `sa` | **Password**: `password`

### Option 2: Production MySQL Database
To use a physical MySQL database:
1. Open your MySQL client and create a schema:
   ```sql
   CREATE DATABASE IF NOT EXISTS command_tracker_db;
   ```
2. Open [application.properties](file:///c:/Users/Abhishek%20Gowda%20B%20R/OneDrive/Desktop/KODNEST/kodnest%20intern/kodnest%20project%20internship/backend/src/main/resources/application.properties) and switch database configurations:
   - Comment out the H2 section.
   - Uncomment the MySQL database section and update your credentials:
     ```properties
     spring.datasource.url=jdbc:mysql://localhost:3306/command_tracker_db?useSSL=false&serverTimezone=UTC
     spring.datasource.username=YOUR_MYSQL_USERNAME
     spring.datasource.password=YOUR_MYSQL_PASSWORD
     ```
3. Database tables are generated automatically by Hibernate DDL updates on boot. (Schema structure is detailed in [schema.sql](file:///c:/Users/Abhishek%20Gowda%20B%20R/OneDrive/Desktop/KODNEST/kodnest%20intern/kodnest%20project%20internship/schema.sql)).

---

## 💻 Running the Application

### 🟢 1. Running the Spring Boot Backend

1. **Requirements**: Java SDK 17+ and Maven.
2. Open your terminal or IDE, navigate to the `backend/` folder:
   ```bash
   cd backend
   ```
3. Run the application:
   - **Using Maven Command Line**:
     ```bash
     mvn spring-boot:run
     ```
   - **Using IDE (Eclipse, IntelliJ, VS Code)**:
     Import the `backend/` directory as a Maven project and run `CommandTrackerApplication.java` as a Java Application.
4. The server will run at: `http://localhost:8080`

### 🔵 2. Running the React Frontend

1. **Requirements**: Node.js (v18+) and npm.
2. Open your terminal, navigate to the `frontend/` folder:
   ```bash
   cd frontend
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the Vite dev server:
   ```bash
   npm run dev
   ```
5. Open your web browser and navigate to: `http://localhost:5173`

---

## 🧪 API Verification & Testing Support

A comprehensive Postman Collection is provided in the workspace root at:
[Command_Tracker_API.postman_collection.json](file:///c:/Users/Abhishek%20Gowda%20B%20R/OneDrive/Desktop/KODNEST/kodnest%20intern/kodnest%20project%20internship/Command_Tracker_API.postman_collection.json)

### Importing to Postman:
1. Open Postman.
2. Click **Import** in the top bar.
3. Drag and drop the `Command_Tracker_API.postman_collection.json` file.
4. Once imported, click on the **Full-Stack Command Tracker API** collection.
5. Execute the **Authentication -> User Login** request. The test script configured in the response will automatically cache the JWT token.
6. Run all other requests (Commands, Users, Analytics) seamlessly!
