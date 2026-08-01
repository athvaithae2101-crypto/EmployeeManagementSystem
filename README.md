# NexEmploy - Employee Management System (EMS)

NexEmploy is a modern, responsive, and fully-featured Employee Management System (EMS) built as a single-page web application (SPA). It provides role-based navigation, statistics metrics with live Chart.js visualization, full CRUD operations on employees, attendance tracking, and performance feedback reviews.

## 🚀 Features

### 1. User Authentication
*   **Secure Session Simulation**: Simulates database user sessions.
*   **Role-Based Access Control**:
    *   **Admin**: Full CRUD capabilities over employees, can log/delete attendance logs, submit performance evaluations, and view global dashboards.
    *   **Employee**: Can register check-in/out, view personal attendance logs, and see their own performance evaluation history.
*   **Password Toggle**: Show/hide password in the login window.
*   **Default Accounts**:
    *   **Admin**: Username `admin` | Password `admin123`
    *   **Employee**: Username `employee` | Password `emp123`

### 2. Employee CRUD Operations (Admin Only)
*   **Interactive Register Modal**: Add new employee details (Name, Email, Department, Position, Salary, Hire Date).
*   **Automatic Credentials Generator**: Adding a new employee dynamically generates their login credentials (e.g. name of employee + index ID, password: `password123`).
*   **Real-time Edit**: Modify record details instantly.
*   **Cascading Purge**: Deleting an employee automatically purges all their attendance records, evaluations, and login credentials.
*   **Search & Filters**: Quick-filter by department or name/email.

### 3. Attendance Tracking
*   **Today's Log**: Fast check-in/out with radio buttons (Present / Absent / Leave).
*   **Historical Logs**: Browse records of all historical attendance entries.
*   **Date Filters (Admin)**: Review corporate logs for a specific calendar date.

### 4. Performance Management
*   **Star Selection UI**: Beautiful 5-star rating widget to evaluate employees.
*   **Evaluation Logs**: Write comments alongside ratings.
*   **Average Metrics**: Shows running averages across all reviews.

### 5. Interactive Dashboard
*   **Overview Stats**: Instant count of total employees, present ratios, and rating averages.
*   **Attendance Doughnut Chart**: Live chart representing distribution of today's attendance statuses (Present/Absent/Leave).
*   **Performance Bar Chart**: Ratings counts distribution bar chart.
*   **Feedback feed**: Highlights recent evaluation comment bubbles.

---

## 🛠️ Architecture & Technologies Used

*   **Frontend Library**: HTML5, Vanilla JavaScript (ES6+), CSS Grid/Flexbox
*   **Styling**: Bootstrap 5.3 (via CDN) & FontAwesome Icons v6.4
*   **Data Visualization**: Chart.js v4.0 (via CDN)
*   **Database Emulation**: `localStorage` JSON-based relational layers mapping tables (`users`, `employees`, `attendance`, `performance`).

---

## 💻 How to Run the Application

Since this application is built entirely as a single-page web app using local storage for database transactions, there are **no backend servers or dependencies to install**. You can run it instantly using any of the following methods:

### Method 1: Direct File Launch (Recommended)
1. Double-click the `index.html` file or drag it directly into any modern web browser (Google Chrome, Firefox, Microsoft Edge, Safari).
2. The application will initialize the database with seed data automatically on first load.

### Method 2: Live Server (VS Code / Python)
If you prefer running it through a local HTTP server:
1. Open your terminal in the `project2` folder.
2. Run a simple Python server:
   ```bash
   python -m http.server 8000
   ```
3. Open your browser and navigate to: [http://localhost:8000](http://localhost:8000)

---

## 💾 Local Storage Database Schemas

The following entities are simulated inside your browser's local storage under key namespace prefixes `nexemploy_*`:

*   **`users`**: `{ id, username, password, role, employee_id }`
*   **`employees`**: `{ id, name, email, department, position, salary, hire_date }`
*   **`attendance`**: `{ id, employee_id, date, status }`
*   **`performance`**: `{ id, employee_id, review_date, rating, comments }`
