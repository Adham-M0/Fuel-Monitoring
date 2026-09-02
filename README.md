# ⛽ Fuel Tracker

A lightweight, mobile-responsive web application designed to track vehicle fuel consumption, monthly expenses, distance traveled, and fuel efficiency over time using **Firebase Firestore** as a real-time cloud backend.

---

## ✨ Features

* **Real-Time Cloud Synchronization:** Powered by Firebase Firestore so your fuel logs instantly update across all connected devices.
* **Instant KPI Cards:** Displays total money spent and total kilometers driven for the current calendar month.
* **Efficiency Analytics:** Calculates fuel consumption in **KM/Liter** ($(\text{Distance}) / (\text{Total Cost} / \text{Price per Liter})$) and visualizes trends using Chart.js.
* **Monthly Summary Pivot Table:** Automatically aggregates historical data into monthly totals (Spent, Distance, Avg Efficiency).
* **Local Storage Persistence:** Remembers your last entered price per liter for quicker data entry on subsequent refills.
* **Full CRUD Operations:** Add new entries, delete individual logs, or clear all history with a single tap.

---

## 🛠️ Built With

* **Frontend:** HTML5, JavaScript (ES6+ Modules), [Tailwind CSS CDN](https://tailwindcss.com/)
* **Charts:** [Chart.js](https://www.chartjs.org/)
* **Database & Hosting:** [Firebase Cloud Firestore](https://firebase.google.com/) & GitHub Pages

---

## 🚀 Getting Started

### Prerequisites

* A modern web browser (Chrome, Firefox, Safari, Edge).
* A free [Firebase account](https://console.firebase.google.com/).

### Setup Instructions

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Adham-M0/Fuel-Monitor.git](https://github.com/Adham-M0/Fuel-Monitor.git)
   cd Fuel-Monitor
