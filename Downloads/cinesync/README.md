# CineSync 🎬

**A Smart Movie Ticket Booking System with Real-Time Seat Management**

CineSync is a full-stack movie ticket booking application that helps users discover nearby cinemas, explore movies and showtimes, select seats, and manage their bookings through an interactive interface.

The system focuses on reliable and concurrent seat booking, database transaction management, and real-time communication. It demonstrates how Operating System and DBMS concepts can be implemented in a practical application.

## ✨ Features

### 🎥 Cinema Discovery
- Find cinemas based on your current location or a manually entered city, area, or pincode.
- View nearby cinemas sorted by distance.
- Filter cinemas by available amenities.
- Sort results by nearest, cheapest, or earliest showtime.
- Explore cinema locations through an interactive radar visualization.

### 🎟️ Movie & Ticket Booking
- Browse movies and available showtimes at selected cinemas.
- View real-time seat availability.
- Interactive seat selection with different seating categories:
  - Classic
  - Prime
  - Premium
- Automatically find the best available seats together.
- Book multiple seats in a single transaction.
- Temporary seat reservations with an automatic hold timer.
- Server-side ticket price calculation to prevent client-side price manipulation.

### 💳 Payment Management
- Integrated demo payment checkout.
- Optional Razorpay test-mode integration.
- Payment verification before confirming bookings.
- Transaction rollback when payment or booking operations fail.
- Booking confirmation with ticket details.

### 🍿 Food Ordering
- Browse available food and beverages.
- Add snacks to confirmed bookings.

### 💬 Real-Time Movie Chat
- Movie-specific chat rooms using Socket.IO.
- Instant message delivery without refreshing the page.
- Join and leave movie chat rooms.
- Movie ratings and reviews interface.

### 🧪 ACID Transaction Lab
An interactive database laboratory that demonstrates the four ACID properties using actual MySQL transactions.

| Property | Demonstration |
|---|---|
| Atomicity | Transaction rollback versus partial updates |
| Consistency | Database constraints and validation |
| Isolation | Concurrent transactions and row-level locking |
| Durability | Committed data verification using a new database connection |

The experiments use separate laboratory tables and do not modify actual bookings.

### ⚙️ Additional Features
- Live system activity log for booking and transaction events.
- Automatic release of expired seat reservations using a background scheduler.
- Light and dark themes.
- Responsive, mobile-friendly interface.

## 🛠️ Tech Stack

**Frontend**
- HTML5
- CSS3
- JavaScript

**Backend**
- Python
- Flask
- Flask-SocketIO
- Socket.IO

**Database**
- MySQL
- MySQL Connector

**Integrations**
- Razorpay (optional test-mode payment integration)
- Browser Geolocation API

## 🧠 Operating Systems & DBMS Concepts

CineSync implements several core concepts from Operating Systems and Database Management Systems.

| Concept | Implementation |
|---|---|
| Process Synchronization | Synchronization of concurrent booking operations |
| Critical Section | Protected seat-booking operations |
| Semaphores | Limiting concurrent booking operations |
| Deadlock Prevention | Acquiring seat locks in a consistent order |
| Deadlock Detection | Separate MySQL deadlock demonstration |
| Background Scheduling | Automatic release of expired seat holds |
| ACID Properties | Transaction-based booking and payment |
| Row-Level Locking | MySQL `SELECT ... FOR UPDATE` |
| Database Constraints | UNIQUE and CHECK constraints |
| Database View | `available_seats_per_show` |
| Database Trigger | `seat_status_change` |
| Stored Procedure | `ConfirmBooking` |

## 📁 Project Structure

```text
CineSync/
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── backend/
│   ├── app.py
│   ├── database.py
│   ├── payment_config.py
│   ├── schema.sql
│   ├── geo.py
│   ├── activity.py
│   ├── scheduler.py
│   ├── acid_lab.py
│   ├── deadlock_demo.py
│   ├── seed_shows.py
│   ├── requirements.txt
│   ├── migrate_to_phase3.py
│   └── migrate_to_phase4.py
│
└── README.md
```

## 🚀 Getting Started

### Prerequisites

Make sure you have installed:

- Python
- MySQL Server
- Git
- A modern web browser

### 1. Clone the Repository

```bash
git clone https://github.com/tanyacodes-gif/cinesync.git
cd cinesync
```

### 2. Set Up the Database

Start your MySQL server and execute:

```bash
mysql -u root -p < backend/schema.sql
```

This creates the CineSync database, tables, sample cinemas, movies, food items, and DBMS objects.

Generate upcoming shows and seats:

```bash
cd backend
python seed_shows.py
```

### 3. Configure Database Connection

Open `backend/database.py` and update the MySQL credentials:

```python
DB_CONFIG = {
    "host": "localhost",
    "user": "root",
    "password": "your_mysql_password",
    "database": "cinesync"
}
```

### 4. Install Dependencies

From the `backend` directory, run:

```bash
pip install -r requirements.txt
```

### 5. Configure Payment

The application uses demo checkout mode by default.

To enable Razorpay test payments, configure your test credentials in `backend/payment_config.py` and set:

```python
PAYMENT_MODE = "razorpay"
```

Never upload real payment credentials or secret keys to a public repository.

### 6. Run the Backend

From the `backend` directory:

```bash
python app.py
```

### 7. Run the Frontend

Open another terminal window and navigate to the frontend directory:

```bash
cd cinesync/frontend
python -m http.server 8000
```

Open the application:

```text
http://localhost:8000
```

## 🔬 Key Technical Highlights

- **Concurrency Control:** Prevents multiple users from booking the same seat through MySQL row-level locks.
- **Atomic Group Booking:** Ensures that a multi-seat booking succeeds or rolls back as a single transaction.
- **Deadlock Prevention:** Acquires seat locks in a consistent order to reduce circular wait.
- **Automatic Seat Release:** A background scheduler releases reservations after their hold period expires.
- **Secure Price Calculation:** Ticket prices are calculated on the backend rather than trusted from browser input.
- **Real-Time Communication:** Socket.IO enables instant movie-specific chat updates.
- **Transaction Observability:** System activity logs and the ACID Lab make database operations easier to understand and demonstrate.

## ⚠️ Notes

- The included cinema names and coordinates are sample demonstration data and should be replaced with verified venue information for real-world use.
- MySQL 8.0.16 or later is recommended for the CHECK constraint experiments.
- Razorpay integration requires your own test credentials.
- Configure credentials securely before deploying the application publicly.

## 👩‍💻 Author

**Tanya Agarwal**

B.Tech Computer Science Student

- GitHub: [@tanyacodes-gif](https://github.com/tanyacodes-gif)

---

*Built to explore the practical application of Operating Systems, Database Management Systems, and full-stack web development.*
