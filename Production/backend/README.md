# Suryamitra Job Matching System - Backend

## Overview
Flask-based backend API for the Suryamitra Job Matching System with machine learning capabilities.

## Features
- 10,158+ candidate database
- Machine learning job matching
- Admin and employer APIs
- Real-time analytics
- SQLite database with trained ML models

## Quick Start

### Prerequisites
- Python 3.11+
- pip3

### Installation
```bash
# Install dependencies
pip3 install -r requirements.txt

# Run the server
python3 src/main.py
```

The backend will start on `http://localhost:5001`

## API Endpoints

### Admin Routes (`/api/admin/`)
- Dashboard statistics
- Candidate management
- ML model training
- Analytics and reports

### Employer Routes (`/api/employer/`)
- Job posting management
- Candidate matching
- Job applications

### Authentication
- Admin: `admin` / `admin123`
- Employer: `employer` / `employer123`

## Database
- Pre-loaded with 10,158 candidates
- SQLite database located at `src/database/app.db`
- Trained ML models included

## Configuration
- CORS enabled for frontend integration
- Listens on `0.0.0.0:5001` for external access
- Debug mode enabled for development

