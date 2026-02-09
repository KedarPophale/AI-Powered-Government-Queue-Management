# System Design Document

## Architecture Overview
The system follows a web-based client-server architecture consisting of frontend, backend APIs, database, and AI logic modules.

## Technology Stack
- Backend: Python (Flask), Flask-CORS
- Frontend: HTML, CSS (Bootstrap), JavaScript
- Database: SQLite
- AI Logic: Rule-based simulated AI module

## Component Design

### Frontend
- Web interface for users and admins
- Appointment booking workflow
- Admin dashboard for monitoring queues

### Backend
- REST APIs for authentication, booking, AI recommendations, and analytics
- Session-based user management

### Database
- Stores users, banks, services, appointments, and OTP data

### AI Module
- Predicts best visiting time
- Estimates waiting duration
- Identifies peak and non-peak hours

## Data Flow
1. User logs in using OTP
2. User selects bank and service
3. AI recommends optimal time
4. User books appointment
5. Digital token is generated
6. Admin dashboard updates in real time

## Security
- OTP-based authentication
- Role-based access control
- Session management

## Scalability & Future Scope
- Cloud deployment support
- Real AI model integration
- SMS gateway integration
- Mobile application
- Multilingual and voice-based support
