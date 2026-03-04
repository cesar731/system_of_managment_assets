# 📦 System of Management Assets

> **Inventory Management System** - A full-stack web application for tracking and managing IT assets only for **OTD** with automatic serial number generation.

<div align="center">

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

</div>

---

## ✨ Features

### Asset Management
- ✅ **CRUD Operations** - Create, read, update, and delete assets
- ✅ **Automatic Serial Generation** - Prefix-based serials (e.g., `K00001`, `MON00002`)
- ✅ **Batch Creation** - Add multiple assets of the same type at once
- ✅ **Data export in Excel** - Excellent handling of information for reports

### User Interface
- ✅ **Modern Dark Blue Theme** - Sleek UI with glassmorphism effects
- ✅ **Responsive Design** - Works on desktop, tablet, and mobile
- ✅ **Real-time Filtering** - Search by serial, item name, date, or destination

### Administration
- ✅ **Admin Authentication** - Password-protected admin panel
- ✅ **Asset Statistics** - Dashboard with key metrics
- ✅ **Audit Trail** - Track entry/exit dates and destinations

---
## 🏗️ Project Structure


**En progreso hacia cambios futuros**

---

## 🚀 Quick Start

### Prerequisites
- **Node.js** ≥ 18.x
- **Python** ≥ 3.12 or 10
- **MySQL** ≥ 8.0

## 2️⃣ How to start Backend Setup

cd Backend

Remember to create or start your virtual environment with the following command

If you have a virtual environment already create you can use:

source venv/Scripts/activate

If it is not yet created:

python -m venv venv

# Install dependencies
pip install -r requirements.txt

# Run server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

## How to start Frontend

cd Frontend

# Install dependencies
npm install

# Run development server
npm run dev

## Access the Application 

URL's

## 🌐 Frontend
http://localhost:3000 
📚 API Docs
http://localhost:8000/docs
Admin Password: ########

<div align="center">

Made with ❤️ by **OTD Team Development**
System of Management Assets — Track. Manage. Succeed.

</div>
