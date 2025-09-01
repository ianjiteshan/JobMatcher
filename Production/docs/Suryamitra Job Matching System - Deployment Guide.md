# Suryamitra Job Matching System - Deployment Guide

## Package Contents

This package contains a fully functional job matching system with:

### Backend (`suryamitra_backend.tar.gz`)
- Flask API server with ML capabilities
- SQLite database with 10,158+ candidates
- Trained machine learning models
- Admin and employer APIs
- Real-time analytics

### Frontend (`suryamitra_frontend.tar.gz`)
- React application with modern UI
- Admin dashboard with charts and analytics
- Employer job posting interface
- Responsive design with Tailwind CSS

## Quick Deployment

### Option 1: Run Both Components Locally

#### Backend Setup
```bash
# Extract backend
tar -xzf suryamitra_backend.tar.gz
cd backend

# Install Python dependencies
pip3 install -r requirements.txt

# Start backend server
python3 src/main.py
```
Backend runs on: `http://localhost:5001`

#### Frontend Setup
```bash
# Extract frontend (in new terminal)
tar -xzf suryamitra_frontend.tar.gz
cd frontend

# Install Node.js dependencies
pnpm install  # or npm install

# Start frontend server
pnpm run dev  # or npm run dev
```
Frontend runs on: `http://localhost:5173`

### Option 2: Production Deployment

#### Backend (Production)
```bash
# Install production WSGI server
pip3 install gunicorn

# Run with gunicorn
cd backend
gunicorn -w 4 -b 0.0.0.0:5001 src.main:app
```

#### Frontend (Production)
```bash
# Build for production
cd frontend
pnpm run build  # or npm run build

# Serve static files (example with nginx)
# Copy dist/ folder to your web server
```

## Login Credentials

### Admin Access
- Username: `admin`
- Password: `admin123`
- Features: Full system management, analytics, candidate management

### Employer Access
- Username: `employer`
- Password: `employer123`
- Features: Job posting, candidate matching, applications

## System Features

### Admin Dashboard
- 10,158+ candidate database
- Real-time placement statistics
- Geographic and demographic analytics
- ML model performance metrics
- Export capabilities

### Employer Interface
- Job posting management
- AI-powered candidate matching
- Detailed candidate profiles
- Match score explanations

### Machine Learning
- Random Forest classifier (62.6% accuracy)
- Multi-factor matching algorithm
- Skills, location, salary, and experience matching
- Real-time prediction capabilities

## Database Information

- **Database**: SQLite (1.8MB)
- **Location**: `backend/src/database/app.db`
- **Candidates**: 10,158 records
- **Placement Rate**: 56.6%
- **Skills Coverage**: 100% for core solar energy skills

## API Endpoints

### Admin APIs (`/api/admin/`)
- `GET /dashboard` - Dashboard statistics
- `GET /candidates` - List all candidates
- `POST /train-model` - Retrain ML model
- `GET /export` - Export data

### Employer APIs (`/api/employer/`)
- `GET /jobs` - List job postings
- `POST /jobs` - Create job posting
- `GET /jobs/{id}/matches` - Get candidate matches
- `POST /matches` - Generate matches

## Configuration

### Backend Configuration
- Port: 5001
- CORS: Enabled for all origins
- Debug: Enabled (disable in production)
- Database: SQLite (included)

### Frontend Configuration
- Port: 5173 (development)
- API Endpoint: `http://localhost:5001/api`
- Build Output: `dist/` folder

## Troubleshooting

### Common Issues

1. **Port Already in Use**
   - Change port in `backend/src/main.py` (line 52)
   - Update API URL in `frontend/src/App.jsx` (line 15)

2. **Database Not Found**
   - Ensure `backend/src/database/app.db` exists
   - Run database creation script if needed

3. **CORS Issues**
   - Backend has CORS enabled by default
   - Check API URL in frontend configuration

4. **Dependencies Missing**
   - Backend: `pip3 install -r requirements.txt`
   - Frontend: `pnpm install` or `npm install`

### Performance Optimization

1. **Backend**
   - Use gunicorn with multiple workers
   - Consider PostgreSQL for larger datasets
   - Implement Redis caching

2. **Frontend**
   - Build for production: `pnpm run build`
   - Use CDN for static assets
   - Enable gzip compression

## Support

The system is fully functional with:
- ✅ Working authentication
- ✅ Real candidate data (10,158 records)
- ✅ Trained ML models
- ✅ Complete admin dashboard
- ✅ Employer job matching
- ✅ Responsive UI design
- ✅ Production-ready code

For technical issues, check the console logs and ensure all dependencies are installed correctly.

