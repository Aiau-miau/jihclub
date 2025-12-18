# 🎓 JIHC Clubs - Full-Stack Web Application

**Final Exam Project - Full-Stack Web Technologies**

A comprehensive web application for managing campus events and club activities at Jambyl Innovation High College (JIHC). This project demonstrates full-stack development with separate frontend and backend implementations.

## 🌐 Live Demo

**Frontend Application:** [http://146.103.117.133:5176/](http://146.103.117.133:5176/)

**Backend API:** Available at the same domain with `/api` prefix

---

## 📋 Project Overview

JIHC Clubs is a full-featured event management system that allows:
- **Students** to browse events, register for activities, request new events, and manage their profiles
- **Administrators** to manage events, approve/reject event requests, and oversee the entire system

The application includes user authentication, role-based access control, calendar integration, and a modern, responsive UI.

---

## 🛠 Technology Stack

### Frontend
- **Framework:** Vue.js 3 (Composition API)
- **Routing:** Vue Router 4
- **State Management:** Pinia
- **HTTP Client:** Axios
- **Styling:** Tailwind CSS
- **Build Tool:** Vite
- **UI Components:** Custom glass-morphism design
- **Animation:** LiquidEther (WebGL-based interactive background)

### Backend
- **Framework:** FastAPI (Python)
- **ORM:** SQLAlchemy
- **Database:** SQLite (can be upgraded to PostgreSQL)
- **Authentication:** JWT (JSON Web Tokens)
- **Security:** OAuth2 Password Bearer, bcrypt password hashing
- **CORS:** Configured for frontend integration
- **API Documentation:** FastAPI auto-generated docs

---

## ✨ Features

### 🔐 Authentication & Authorization
- User registration and login
- JWT token-based authentication
- Role-based access control (Student/Admin)
- Protected routes
- Session management (sessionStorage)

### 📅 Event Management
- **CRUD Operations:**
  - Create new events (Admin)
  - Read/Browse all events
  - Update event details (Admin)
  - Delete events (Admin)
- Event registration system
- Event status tracking (Upcoming/Finished)
- Event capacity management
- Image upload for events

### 📆 Calendar System
- **Desktop View:** Monthly calendar grid
- **Mobile View:** Weekly timeline view
- Visual event display
- Day/Week navigation
- Event details on click

### 👤 User Features
- Personal profile management
- Photo upload
- View registered events
- Event request submission
- Track request status (Pending/Approved/Rejected)

### 👨‍💼 Admin Features
- Full event management (CRUD)
- Event request approval/rejection
- User management
- Event statistics
- AI-powered event description generation (optional)

### 🎨 UI/UX Features
- Responsive design (mobile-first)
- Glass-morphism design system
- Interactive animations (LiquidEther)
- Modal windows for details
- Loading states
- Error handling
- Search and filter functionality
- Burger menu for mobile devices

---

## 📁 Project Structure

```
jihclubs/
├── frontend/
│   ├── src/
│   │   ├── components/      # Reusable components
│   │   │   ├── Footer.vue
│   │   │   ├── JIHCLogo.vue
│   │   │   └── LiquidEther.vue
│   │   ├── pages/          # Page components
│   │   │   ├── Home.vue
│   │   │   ├── Login.vue
│   │   │   ├── Register.vue
│   │   │   ├── EventsList.vue
│   │   │   ├── Calendar.vue
│   │   │   ├── Profile.vue
│   │   │   ├── MyEvents.vue
│   │   │   ├── MyRequests.vue
│   │   │   ├── EventRequest.vue
│   │   │   ├── EventDetails.vue
│   │   │   ├── AdminPanel.vue
│   │   │   ├── AdminLogin.vue
│   │   │   └── AdminRegister.vue
│   │   ├── router.js       # Route configuration
│   │   ├── stores/         # Pinia stores
│   │   │   └── auth.js
│   │   ├── services/       # API services
│   │   │   └── api.js
│   │   ├── App.vue         # Root component
│   │   └── main.js         # Entry point
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
│
├── backend/
│   ├── main.py             # FastAPI application
│   ├── models.py           # SQLAlchemy models
│   ├── schemas.py          # Pydantic schemas
│   ├── database.py         # Database configuration
│   ├── requirements.txt    # Python dependencies
│   └── .env.example        # Environment variables template
│
└── README.md
```

---

## 🚀 Installation & Setup

### Prerequisites
- **Node.js** 18+ and npm
- **Python** 3.12+
- **Git**

### Backend Setup

1. **Navigate to backend directory:**
```bash
cd backend
```

2. **Create virtual environment:**
```bash
python3 -m venv venv
# On Windows: python -m venv venv
```

3. **Activate virtual environment:**
```bash
# macOS/Linux:
source venv/bin/activate

# Windows:
venv\Scripts\activate
```

4. **Install dependencies:**
```bash
pip install -r requirements.txt
```

5. **Set up environment variables (optional):**
```bash
cp .env.example .env
# Edit .env and add your SECRET_KEY and OPENAI_API_KEY (optional)
```

6. **Run database migrations:**
The database will be created automatically on first run.

7. **Start the backend server:**
```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Backend will be available at `http://localhost:8000`
API documentation at `http://localhost:8000/docs`

### Frontend Setup

1. **Navigate to frontend directory:**
```bash
cd frontend
```

2. **Install dependencies:**
```bash
npm install
```

3. **Start development server:**
```bash
npm run dev
```

Frontend will be available at `http://localhost:5173`

4. **Build for production:**
```bash
npm run build
```

---

## 🔑 Default Credentials

### Admin Account
- **Email:** `admin@jihc.kz`
- **Password:** `admin123`

### Test Student Account
Create a new account via the registration page or use:
- **Email:** `student@test.com`
- **Password:** (create your own)

---

## 📡 API Endpoints

### Authentication
- `POST /api/login` - User login
- `POST /api/register` - User registration
- `GET /api/me` - Get current user info

### Events
- `GET /api/events` - Get all events
- `GET /api/events/{id}` - Get event details
- `POST /api/events` - Create event (Admin only)
- `PUT /api/events/{id}` - Update event (Admin only)
- `DELETE /api/events/{id}` - Delete event (Admin only)
- `GET /api/events/{id}/stats` - Get event statistics
- `POST /api/events/{id}/register` - Register for event
- `GET /api/events/{id}/is-registered` - Check registration status

### Calendar
- `GET /api/calendar?year={year}&month={month}` - Get calendar data

### Event Requests
- `GET /api/event-requests` - Get all requests (Admin only)
- `POST /api/event-requests` - Create event request (Student only)
- `PUT /api/event-requests/{id}/approve` - Approve request (Admin only)
- `PUT /api/event-requests/{id}/reject` - Reject request (Admin only)

### User Profile
- `GET /api/my-events` - Get user's registered events
- `GET /api/my-requests` - Get user's event requests
- `PUT /api/profile` - Update user profile
- `POST /api/profile/photo` - Upload profile photo

### AI Features (Optional)
- `POST /api/generate-description` - Generate event description using AI

**Full API Documentation:** Available at `/docs` endpoint when backend is running

---

## 🎯 Frontend Requirements Compliance

### ✅ Routing (5+ pages)
- `/` - Home page
- `/login` - User login
- `/register` - User registration
- `/events` - Events list
- `/events/:id` - Event details
- `/calendar` - Calendar view
- `/profile` - User profile
- `/my-events` - User's registered events
- `/my-requests` - User's event requests
- `/event-request` - Create event request
- `/admin` - Admin panel
- `/admin/login` - Admin login

### ✅ State Management
- **Pinia Store** (`stores/auth.js`)
  - User authentication state
  - Token management
  - User data

### ✅ API Integration
- **Axios** with interceptors
- Token injection in headers
- Error handling (401 auto-logout)
- Loading states
- Error states
- Empty states

### ✅ Form Validation
- Login form validation
- Registration form validation
- Event creation/editing forms
- Event request forms
- Profile update forms

### ✅ UI/UX
- **Tailwind CSS** for styling
- **Glass-morphism** design system
- Responsive design (mobile-first)
- Loading indicators
- Success/error notifications
- Modal windows
- Search functionality
- Filter functionality

### ✅ Protected Routes
- Route guards (`router.js`)
- Role-based access control
- Admin-only routes
- Student-only routes
- Automatic redirects

### ✅ CRUD Operations
- **Create:** Events, Event Requests, Profile updates
- **Read:** Events, Calendar, Profile, Requests
- **Update:** Events (Admin), Profile
- **Delete:** Events (Admin)

---

## 🎯 Backend Requirements Compliance

### ✅ Architecture
- **Controllers/Routers:** FastAPI route handlers
- **Services:** Business logic in route handlers
- **Models:** SQLAlchemy ORM models
- **Schemas:** Pydantic validation schemas
- **Middleware:** CORS, Authentication
- **Config:** Environment variables

### ✅ Authentication
- **JWT** access tokens
- **OAuth2** Password Bearer flow
- **Role-based** access control (Student/Admin)
- **Password hashing** with bcrypt

### ✅ REST API
- Full CRUD operations
- Request validation (Pydantic)
- Error handling (400/401/403/404/500)
- File upload support (images)
- Pagination ready (can be extended)

### ✅ Database
- **SQLAlchemy** ORM
- **SQLite** (production-ready for PostgreSQL)
- Relationships between entities
- Automatic migrations

### ✅ Documentation
- **Swagger UI** at `/docs`
- **ReDoc** at `/redoc`
- Auto-generated from code

### ✅ Logging
- FastAPI built-in logging
- Error logging
- Request logging

---

## 🚀 Deployment

### Frontend Deployment
The frontend is deployed and accessible at:
**Live URL:** [http://146.103.117.133:5176/](http://146.103.117.133:5176/)

**Deployment Steps:**
1. Build the project: `npm run build`
2. Deploy `dist/` folder to hosting service
3. Configure API base URL

### Backend Deployment
Backend API is deployed and accessible at the same domain with `/api` prefix.

**Deployment Steps:**
1. Set environment variables (SECRET_KEY, DATABASE_URL, etc.)
2. Install dependencies: `pip install -r requirements.txt`
3. Run migrations (if using PostgreSQL)
4. Start server: `uvicorn main:app --host 0.0.0.0 --port 8000`

---

## 📱 Pages & Features

### Public Pages
- **Home** - Landing page with upcoming events preview
- **Login** - User authentication
- **Register** - New user registration

### Student Pages
- **Events List** - Browse all events with search
- **Event Details** - View event details and register
- **Calendar** - Monthly/Weekly calendar view
- **Profile** - Manage personal information
- **My Events** - View registered events
- **My Requests** - Track event request status
- **Event Request** - Submit new event request

### Admin Pages
- **Admin Panel** - Full event management
  - Events CRUD
  - Event requests approval/rejection
  - User management
- **Admin Login** - Admin authentication

---

## 🎨 Design Features

### Glass-morphism
- Translucent cards and buttons
- Backdrop blur effects
- Modern, elegant UI

### Responsive Design
- Mobile-first approach
- Breakpoints: sm (640px), md (768px), lg (1024px)
- Burger menu for mobile navigation
- Adaptive calendar views (monthly/weekly)

### Animations
- LiquidEther interactive background (Home page)
- Smooth transitions
- Hover effects
- Loading animations

---

## 🔒 Security Features

- JWT token authentication
- Password hashing (bcrypt)
- Role-based access control
- Protected API endpoints
- CORS configuration
- Input validation
- XSS protection (Vue.js built-in)
- CSRF protection (token-based)

---

## 📊 Database Schema

### Users
- id, email, password_hash, full_name, group, role, photo_url, created_at

### Events
- id, title, description, date, start_time, location, max_participants, image_url, created_by, created_at

### Event Registrations
- id, user_id, event_id, registered_at

### Event Requests
- id, user_id, title, description, date, start_time, location, max_participants, image_url, status, created_at

---

## 🤖 AI Integration (Optional)

The system includes optional AI-powered event description generation:

### Setup
1. Get OpenAI API key from https://platform.openai.com/api-keys
2. Add to `.env` file: `OPENAI_API_KEY=sk-your-key-here`
3. Restart backend server

### Features
- Smart description generation based on keywords
- Fallback to template-based generation if API key not provided
- Admin can use AI to generate event descriptions

---

## 📝 Git History

The project includes clean commit history with meaningful commit messages:
- Feature implementations
- Bug fixes
- UI improvements
- Documentation updates

---

## 🧪 Testing

### Manual Testing Checklist
- [x] User registration and login
- [x] Event browsing and search
- [x] Event registration
- [x] Calendar navigation
- [x] Profile management
- [x] Event request submission
- [x] Admin event management
- [x] Admin request approval/rejection
- [x] Mobile responsiveness
- [x] Protected routes
- [x] Error handling

---

## 📚 Additional Documentation

- **Frontend Explanation (Kazakh):** `FRONTEND_EXPLANATION_KZ.md`
- **Frontend Summary (Kazakh):** `FRONTEND_SUMMARY_KZ.md`

---

## 👥 Roles & Permissions

### Student Role
- ✅ Browse events
- ✅ Register for events
- ✅ View calendar
- ✅ Manage profile
- ✅ Submit event requests
- ✅ View registered events
- ❌ Create/edit/delete events
- ❌ Approve/reject requests

### Admin Role
- ✅ All student permissions
- ✅ Create/edit/delete events
- ✅ Approve/reject event requests
- ✅ View all users
- ✅ Manage event statistics
- ✅ Use AI description generation

---

## 🐛 Known Issues & Future Improvements

### Potential Enhancements
- [ ] Email notifications
- [ ] Event reminders
- [ ] Export calendar to iCal
- [ ] Advanced filtering
- [ ] Event categories/tags
- [ ] Comments/reviews system
- [ ] Multi-language support
- [ ] Dark mode
- [ ] PWA support

---

## 📄 License

This project is created for educational purposes as part of the Full-Stack Web Technologies course.

---

## 👨‍💻 Author

**Student Project** - Final Exam Submission

**Course:** Full-Stack Web Technologies  
**Institution:** Jambyl Innovation High College (JIHC)  
**Year:** 2025

---

## 🙏 Acknowledgments

- Vue.js team for the excellent framework
- FastAPI for the modern Python web framework
- Tailwind CSS for the utility-first CSS framework
- All open-source contributors

---

## 📞 Support

For issues or questions, please contact the project maintainer or refer to the course instructor.

---

**Last Updated:** December 2025  
**Version:** 1.0.0  
**Status:** ✅ Production Ready

