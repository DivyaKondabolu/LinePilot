# LinePilot – Smart Queue Management System

**LinePilot** is a Python-based queue management system designed to make waiting lines smarter, fairer, and more efficient. It helps organizations such as banks, hospitals, and service centers manage customer queues across multiple locations.

Unlike traditional first-come-first-served queue systems, LinePilot introduces intelligent queue handling that considers missed turns, temporary delays, and customer re-entry.

## 🚀 Features

- **Multi-Location Queue Management:** Manage queues across different service locations.
- **Smart Queue Handling:** Automatically handles customers who miss their turns.
- **Grace Period:** Provides customers with a short time window to return before their turn is skipped.
- **Deferred Queue:** Moves customers who miss their grace period into a deferred queue.
- **Queue Position Recovery:** Allows returning customers to reclaim their original position within a limited return window.
- **Customer Notifications:** Notifies the next customer and the following customer about upcoming turns.
- **Fair Queue Scheduling:** Maintains an organized and transparent queue-management process.

## 💡 How It Works

1. Customers join a queue at a selected service location.
2. LinePilot maintains their queue positions.
3. When a customer's turn arrives, they receive an opportunity to attend within a defined grace period.
4. If the customer does not return within that period, they are moved to the deferred queue.
5. Customers who return within the permitted recovery window can reclaim their original position.
6. The system updates the queue and notifies upcoming customers.

This approach helps reduce unnecessary waiting while maintaining fairness for customers.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Streamlit | User interface |
| SQLite | Database management |

## 📂 Project Structure

```text
LinePilot/
│
├── LinePilot/
│   ├── Application files
│   ├── Database files
│   └── Supporting modules
│
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/DivyaKondabolu/LinePilot.git
```

### 2. Navigate to the project directory

```bash
cd LinePilot/LinePilot
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install streamlit
```

Install any additional dependencies required by the project.

### 6. Run the application

```bash
streamlit run app.py
```

*Replace `app.py` with the actual Streamlit entry-point filename if different.*

## 🎯 Project Objective

The main objective of LinePilot is to improve conventional queue-management systems by introducing flexible queue handling and intelligent scheduling.

It aims to:

- Minimize customer waiting time.
- Reduce confusion caused by missed turns.
- Maintain fairness in queue allocation.
- Improve the overall service experience.
- Support efficient queue management across multiple locations.

## 🔮 Future Enhancements

- Real-time SMS and WhatsApp notifications.
- Live queue tracking for customers.
- QR-code-based queue registration.
- Admin dashboard with queue analytics.
- AI-based waiting-time prediction.
- Cloud-based database integration.

## 👩‍💻 Author

**Sri Divya Kondabolu**

GitHub: [DivyaKondabolu](https://github.com/DivyaKondabolu)

---

⭐ If you find this project interesting, consider giving the repository a star!
