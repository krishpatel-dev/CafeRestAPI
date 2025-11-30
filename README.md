<div>
  <b>Note:</b> The Day 65 project is not included in any repository as it was a Canva-based design project focused on creating beautiful and eye-pleasing website mockups. Since it involved working directly in Canva's visual design platform rather than writing code, there are no source files to include. The project was an excellent exercise in UI/UX design principles and visual aesthetics.
</div>

# 🐍 Cafe API (Rest) with Flask and SQLAlchemy - Day 66

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/downloads/)
[![Flask](https://img.shields.io/badge/Flask-3.0.0-000000.svg)](https://flask.palletsprojects.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0.25-ff0000.svg)](https://www.sqlalchemy.org/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/krishpatel-dev/CafeRestAPI/graphs/commit-activity)


A RESTful API for managing cafe information, built with Flask and SQLAlchemy. This project is part of the Python learning journey.

## 📋 Table of Contents
- [Features](#-features)
- [API Endpoints](#-api-endpoints)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Application](#running-the-application)
- [Usage Examples](#-usage-examples)
- [Database Schema](#-database-schema)
- [Contributing](#-contributing)

## ✨ Features

- RESTful API endpoints for cafe management
- SQLite database with SQLAlchemy ORM
- CRUD operations for cafe information
- Search cafes by location
- Random cafe selection
- Secure API key authentication for write operations

## 🚀 API Endpoints

| Method | Endpoint | Description | Parameters |
|--------|----------|-------------|------------|
| `GET`  | `/` | Home page with API documentation | - |
| `GET`  | `/random` | Get a random cafe | - |
| `GET`  | `/all` | Get all cafes | - |
| `GET`  | `/search` | Search cafes by location | `loc` (required) |
| `POST` | `/add` | Add a new cafe | `name`, `map_url`, `img_url`, `location`, `seats`, `has_toilet`, `has_wifi`, `has_sockets`, `can_take_calls`, `coffee_price` |
| `PATCH` | `/update-price/<cafe_id>` | Update coffee price | `new_price` (required) |
| `DELETE` | `/report-closed/<cafe_id>` | Delete a cafe | `api_key` (required) |

## 🛠 Getting Started

### Prerequisites
- Python 3.8 or higher
- pip (Python package installer)

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd Day-66
   ```

2. **Create and activate a virtual environment**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

### Running the Application

1. **Initialize the database**
   ```bash
   python
   >>> from main import app, db
   >>> with app.app_context():
   ...     db.create_all()
   ```

2. **Start the development server**
   ```bash
   python main.py
   ```

The API will be available at `http://127.0.0.1:5000/`

## 💻 Usage Examples

### Get a random cafe
```http
GET http://127.0.0.1:5000/random
```

### Search cafes by location
```http
GET http://127.0.0.1:5000/search?loc=London
```

### Add a new cafe
```http
POST http://127.0.0.1:5000/add
Content-Type: application/x-www-form-urlencoded

name=Central Perk&map_url=...&img_url=...&location=...
```

### Update coffee price
```http
PATCH http://127.0.0.1:5000/update-price/1?new_price=£3.50
```

### Delete a cafe
```http
DELETE http://127.0.0.1:5000/report-closed/1?api_key=your_api_key
```

## 🗄️ Database Schema

The `cafes` table contains the following columns:
- `id` (Integer, Primary Key)
- `name` (String)
- `map_url` (String)
- `img_url` (String)
- `location` (String)
- `seats` (String)
- `has_toilet` (Boolean)
- `has_wifi` (Boolean)
- `has_sockets` (Boolean)
- `can_take_calls` (Boolean)
- `coffee_price` (String)

## 🤝 Contributing

Contributions are welcome! Here's how you can contribute:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

<div align="center">
  Made with ❤️ and ☕ by <b>Krish</b>
</div>
