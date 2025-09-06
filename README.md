# Connect & Conquer: AI-Powered Career Preparation Platform

[![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?style=for-the-badge&logo=github)](https://github.com/0xp0p3ye/cnc.git)
[![Django](https://img.shields.io/badge/Django-5.2.4-green?style=for-the-badge&logo=django)](https://djangoproject.com/)
[![React](https://img.shields.io/badge/React-19.1.0-blue?style=for-the-badge&logo=react)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-7.0.4-purple?style=for-the-badge&logo=vite)](https://vitejs.dev/)

## 🚀 Overview

**Connect & Conquer** is a comprehensive AI-powered career preparation platform designed to revolutionize how students and professionals prepare for their dream jobs. The platform combines cutting-edge AI technology with practical, real-world preparation tools to maximize career success.

### ✨ Key Features
- 🎯 **AI-Powered Preparation Roadmaps** - Personalized study plans tailored to your goals
- 🎤 **Adaptive Mock Interviews** - Voice and video interviews with AI feedback
- 📄 **ATS-Friendly Resume Builder** - Optimize resumes for Applicant Tracking Systems
- 🏢 **Centralized Company Hub** - Real-time job opportunities and company information
- 📚 **AI Learning Resources** - Curated educational content with progress tracking
- 🤖 **AI Chatbot Assistant** - 24/7 platform guidance and career advice
- 📊 **Progress Tracking** - Detailed analytics and milestone tracking

---

## 📋 Table of Contents

- [Quick Start](#-quick-start)
- [Features](#-features)
- [Technical Stack](#-technical-stack)
- [Installation Guide](#-installation-guide)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
  - [Environment Configuration](#environment-configuration)
- [Architecture](#-architecture)
  - [Backend Architecture](#backend-architecture)
  - [Frontend Architecture](#frontend-architecture)
- [API Documentation](#-api-documentation)
- [Usage Guide](#-usage-guide)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🚀 Quick Start

Get up and running with Connect & Conquer in just a few minutes:

```bash
# Clone the repository
git clone https://github.com/0xp0p3ye/cnc.git
cd cnc

# Set up backend
cd backend
python -m venv env
source env/bin/activate  # On Windows: env\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

# Set up frontend (in a new terminal)
cd ../frontend
npm install
npm run dev
```

Visit `http://localhost:5173` to access the platform!

---

## ✨ Features

### 🎯 AI-Powered Preparation Roadmaps
- **Personalized Study Plans**: AI-generated roadmaps based on your academic background, target role, or specific job description
- **Progress Tracking**: Real-time progress monitoring with completion percentages and milestone tracking
- **Adaptive Learning**: Plans that adapt based on your completion status and performance
- **Time Estimation**: Accurate time estimates for each learning phase

### 🎤 Adaptive Mock Interviews
- **Voice & Video Integration**: Realistic interviews with voice recording, speech-to-text, and webcam support
- **AI-Generated Questions**: Dynamic question generation based on company and role requirements
- **Real-time Feedback**: Instant AI-powered feedback on your responses
- **Multiple Formats**: Support for both voice and text input modes

### 📄 ATS-Friendly Resume Builder
- **ATS Compatibility Analysis**: Comprehensive analysis of resume compatibility with Applicant Tracking Systems
- **Keyword Optimization**: Smart keyword matching against job descriptions
- **Improvement Suggestions**: Actionable recommendations for resume enhancement
- **Score Tracking**: Monitor improvement with detailed scoring metrics

### 🏢 Centralized Company Hub
- **Real-time Job Listings**: Live job opportunities from multiple sources
- **Company Information**: Detailed company profiles, roles, and requirements
- **Direct Application**: Seamless application process with external job boards
- **Search & Filter**: Advanced filtering by role, location, company, and more

### 📚 AI Learning Resources
- **Curated Content**: High-quality educational resources matched to your learning path
- **Multiple Formats**: Videos, articles, tutorials, courses, and documentation
- **Progress Tracking**: Monitor completion of learning materials
- **AI Explanations**: Get detailed explanations for complex topics

### 🤖 AI Chatbot Assistant
- **24/7 Support**: Always-available AI assistant for platform guidance
- **Career Advice**: Personalized career guidance and preparation tips
- **Context Awareness**: Responses tailored to your profile and progress
- **Quick Actions**: Direct access to platform features from chat

### 📊 Progress Tracking & Analytics
- **Visual Dashboards**: Clear progress indicators and completion statistics
- **Performance Metrics**: Detailed analytics on your preparation journey
- **Achievement System**: Celebrate milestones and completed goals
- **Export Reports**: Generate progress reports for your portfolio

---

## 🛠 Technical Stack

### Frontend
- **React 19.1.0** - Modern UI library with hooks and functional components
- **Vite 7.0.4** - Fast build tool and development server
- **React Router DOM 7.7.1** - Client-side routing
- **React Markdown 10.1.0** - Markdown rendering for AI responses
- **Web APIs** - Speech Recognition, Audio/Video, WebRTC

### Backend
- **Django 5.2.4** - High-level Python web framework
- **Django REST Framework 3.16.0** - Powerful API development
- **Django Channels 4.0.0** - WebSocket support for real-time features
- **SimpleJWT 5.5.1** - JWT authentication
- **CORS Headers 4.7.0** - Cross-origin resource sharing

### AI & External Services
- **Google Gemini API** - Advanced AI for content generation and analysis
- **ElevenLabs API** - Text-to-speech for voice interviews
- **RapidAPI JSearch** - Real-time job search integration

### Database & Storage
- **SQLite** - Development database (easily upgradeable to PostgreSQL)
- **Django ORM** - Database abstraction layer

### Development Tools
- **ESLint** - Code linting and formatting
- **Python-dotenv** - Environment variable management
- **Redis** - Caching and production WebSocket support

---

## 📦 Installation Guide

### Prerequisites

Before you begin, ensure you have the following installed on your system:

- **Python 3.10+** - [Download Python](https://www.python.org/downloads/)
- **Node.js 18+** - [Download Node.js](https://nodejs.org/)
- **Git** - [Download Git](https://git-scm.com/downloads)
- **Code Editor** - VS Code, PyCharm, or your preferred editor

### Backend Setup

1. **Clone the Repository**
   ```bash
   git clone https://github.com/0xp0p3ye/cnc.git
   cd cnc/backend
   ```

2. **Create Virtual Environment**
   ```bash
   # Create virtual environment
   python -m venv env
   
   # Activate virtual environment
   # On Windows:
   env\Scripts\activate
   # On macOS/Linux:
   source env/bin/activate
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Environment Configuration**
   ```bash
   # Create .env file
   touch .env  # On Windows: type nul > .env
   ```

5. **Configure Environment Variables**
   Edit the `.env` file in the `backend/` directory:
   ```env
   # Django Configuration
   DJANGO_SECRET_KEY=your-secret-key-here
   DEBUG=True
   
   # AI Services (Required for full functionality)
   GEMINI_API_KEY=your-gemini-api-key
   ELEVENLABS_API_KEY=your-elevenlabs-api-key
   
   # Database (Optional - defaults to SQLite)
   DATABASE_URL=sqlite:///db.sqlite3
   ```

6. **Database Setup**
   ```bash
   # Run migrations
   python manage.py migrate
   
   # Create superuser (optional)
   python manage.py createsuperuser
   ```

7. **Start Backend Server**
   ```bash
   python manage.py runserver
   ```
   
   The backend will be available at `http://localhost:8000`

### Frontend Setup

1. **Navigate to Frontend Directory**
   ```bash
   cd ../frontend
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Start Development Server**
   ```bash
   npm run dev
   ```
   
   The frontend will be available at `http://localhost:5173`

### Environment Configuration

#### Required API Keys

To use all features of Connect & Conquer, you'll need to obtain the following API keys:

1. **Google Gemini API Key**
   - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Create a new API key
   - Add it to your `.env` file as `GEMINI_API_KEY`

2. **ElevenLabs API Key** (Optional - for voice features)
   - Visit [ElevenLabs](https://elevenlabs.io/)
   - Sign up and get your API key
   - Add it to your `.env` file as `ELEVENLABS_API_KEY`

3. **Django Secret Key**
   - Generate a secure secret key:
   ```python
   from django.core.management.utils import get_random_secret_key
   print(get_random_secret_key())
   ```
   - Add it to your `.env` file as `DJANGO_SECRET_KEY`

#### Environment Variables Reference

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `DJANGO_SECRET_KEY` | Django secret key for security | Yes | - |
| `DEBUG` | Enable debug mode | No | True |
| `GEMINI_API_KEY` | Google Gemini API key for AI features | Yes | - |
| `ELEVENLABS_API_KEY` | ElevenLabs API key for voice features | No | - |
| `DATABASE_URL` | Database connection string | No | sqlite:///db.sqlite3 |

### Verification

After setup, verify everything is working:

1. **Backend Health Check**
   ```bash
   curl http://localhost:8000/api/
   ```

2. **Frontend Access**
   - Open `http://localhost:5173` in your browser
   - You should see the Connect & Conquer landing page

3. **API Endpoints Test**
   ```bash
   # Test authentication endpoint
   curl -X POST http://localhost:8000/api/auth/register/ \
     -H "Content-Type: application/json" \
     -d '{"username":"test","email":"test@example.com","password":"testpass123"}'
   ```

### Troubleshooting

#### Common Issues

1. **Port Already in Use**
   ```bash
   # Kill process using port 8000
   lsof -ti:8000 | xargs kill -9
   
   # Or use different port
   python manage.py runserver 8001
   ```

2. **Module Not Found Errors**
   ```bash
   # Ensure virtual environment is activated
   source env/bin/activate  # or env\Scripts\activate on Windows
   
   # Reinstall requirements
   pip install -r requirements.txt
   ```

3. **CORS Errors**
   - Ensure frontend is running on `http://localhost:5173`
   - Check CORS settings in `backend/connect_conquer_backend/settings.py`

4. **Database Migration Issues**
   ```bash
   # Reset migrations (WARNING: This will delete all data)
   rm -rf core/migrations/__pycache__
   rm core/migrations/0*.py
   python manage.py makemigrations
   python manage.py migrate
   ```

#### Getting Help

- Check the [Issues](https://github.com/0xp0p3ye/cnc/issues) page
- Review the [Features Guide](FEATURES_AND_USAGE_GUIDE.md)
- Contact the development team

---

## 🏗 Architecture

### Backend Architecture

#### Database Models

| Model | Description | Key Fields |
|-------|-------------|------------|
| **User** | Django's built-in user model | `username`, `email`, `password` |
| **UserPreparationPlan** | User's personalized study plans | `plan_name`, `academic_details`, `plan_data`, `progress_percentage` |
| **PlanProgress** | Individual topic progress tracking | `topic_name`, `is_completed`, `completion_date`, `user_notes` |
| **LearningTopic** | Available learning topics | `name`, `description`, `related_skills` |
| **LearningResource** | Educational content resources | `title`, `url`, `type`, `associated_topics` |
| **MockInterviewQuestion** | AI-generated interview questions | `question_text`, `difficulty`, `related_skill` |
| **CompanyDrive** | Company and job information | `company_name`, `role`, `domain`, `salary_range` |

#### API Architecture

- **Django REST Framework**: RESTful API design with serializers and view sets
- **JWT Authentication**: Secure token-based authentication with refresh tokens
- **CORS Configuration**: Cross-origin resource sharing for frontend integration
- **WebSocket Support**: Real-time communication via Django Channels
- **AI Integration**: Google Gemini and ElevenLabs API integration

### Frontend Architecture

#### Component Structure

```
src/
├── components/
│   ├── PreparationPlan.jsx      # AI-powered study plan generation
│   ├── MockInterviews.jsx       # Voice/video interview interface
│   ├── ResumeBuilder.jsx        # ATS resume optimization
│   ├── CompanyList.jsx          # Job search and company listings
│   ├── AIChatbot.jsx           # AI assistant chat interface
│   ├── LandingPage.jsx         # Homepage and feature showcase
│   └── Auth/                   # Authentication components
├── services/
│   └── authService.js          # API communication layer
└── styles/                     # Component-specific CSS
```

#### State Management

- **React Hooks**: `useState`, `useEffect` for local state management
- **Context API**: Global authentication state
- **Local Storage**: JWT token persistence
- **Component State**: Feature-specific state management

#### Web APIs Integration

- **Web Speech API**: Real-time speech-to-text for interviews
- **Web Audio API**: Audio playback for AI-generated questions
- **WebRTC**: Video streaming for interview recording
- **MediaDevices API**: Camera and microphone access

---

## 📚 API Documentation

### Authentication Endpoints

| Method | Endpoint | Description | Request Body |
|--------|----------|-------------|--------------|
| `POST` | `/api/auth/register/` | User registration | `{username, email, password}` |
| `POST` | `/api/auth/login/` | User login | `{username, password}` |
| `POST` | `/api/auth/logout/` | User logout | `{refresh_token}` |
| `GET` | `/api/auth/profile/` | Get user profile | - |
| `PUT` | `/api/auth/profile/` | Update user profile | `{field: value}` |

### Core Feature Endpoints

| Method | Endpoint | Description | Request Body |
|--------|----------|-------------|--------------|
| `POST` | `/api/generate_prep_plan/` | Generate AI study plan | `{academic_details, preferred_role OR job_description}` |
| `GET` | `/api/user_plans/` | Get user's saved plans | - |
| `GET` | `/api/plan/<id>/` | Get specific plan details | - |
| `POST` | `/api/update_progress/` | Update topic completion | `{plan_id, topic_name, is_completed}` |
| `POST` | `/api/generate_mock_interview/` | Generate interview questions | `{company_name, job_description}` |
| `POST` | `/api/evaluate_interview_answers/` | Evaluate interview responses | `{company_name, job_description, question_answers[]}` |
| `POST` | `/api/resume_checker/` | Analyze resume (multipart) | `{resume_file, job_description_text}` |
| `GET` | `/api/companies/` | Get job listings | - |
| `POST` | `/api/ai_chatbot/` | AI chatbot interaction | `{message}` |
| `POST` | `/api/ai_topic_explainer/` | Get AI topic explanation | `{topic_name, topic_description, skill_context}` |

### Response Formats

#### Success Response
```json
{
  "status": "success",
  "data": { ... },
  "message": "Operation completed successfully"
}
```

#### Error Response
```json
{
  "status": "error",
  "error": "Error message",
  "details": { ... }
}
```

---

## 🎯 Usage Guide

### Getting Started

1. **Create Account**: Register with email and password
2. **Complete Profile**: Add academic details and career goals
3. **Generate Plan**: Create your first AI-powered preparation plan
4. **Start Learning**: Work through topics and track progress
5. **Practice Interviews**: Take mock interviews to test your skills
6. **Optimize Resume**: Use ATS checker for job applications
7. **Find Jobs**: Browse opportunities in the company hub

### Best Practices

#### Preparation Planning
- Be specific about your target role or company
- Include all relevant academic and project experience
- Regularly update your progress for better recommendations

#### Mock Interviews
- Practice regularly, not just before interviews
- Use both voice and text modes for comprehensive practice
- Review feedback carefully and work on identified gaps

#### Resume Optimization
- Always match your resume to specific job descriptions
- Use the ATS checker for every application
- Implement AI suggestions systematically

#### Learning Resources
- Complete resources in the suggested order
- Take notes and ask AI for clarifications
- Mark topics as completed only when you truly understand them

### Browser Compatibility

- **Chrome 90+** (Recommended for all features)
- **Edge 90+** (Full feature support)
- **Safari 14+** (Most features supported)
- **Firefox 88+** (Basic features, limited voice support)

### Hardware Requirements

- **Microphone**: Required for voice interviews
- **Camera**: Optional for video interviews
- **Headphones**: Recommended for better audio experience
- **Stable Internet**: Required for AI features and real-time processing

---

## 🤝 Contributing

We welcome contributions to Connect & Conquer! Here's how you can help:

### Ways to Contribute

1. **Bug Reports**: Report issues and bugs
2. **Feature Requests**: Suggest new features
3. **Code Contributions**: Submit pull requests
4. **Documentation**: Improve documentation
5. **Testing**: Help test new features

### Development Setup

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Make your changes
4. Run tests: `python manage.py test`
5. Commit changes: `git commit -m 'Add amazing feature'`
6. Push to branch: `git push origin feature/amazing-feature`
7. Open a Pull Request

### Code Standards

- Follow PEP 8 for Python code
- Use ESLint for JavaScript/React code
- Write comprehensive tests
- Update documentation for new features
- Follow conventional commit messages

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- **Google Gemini** for AI capabilities
- **ElevenLabs** for voice synthesis
- **Django** and **React** communities
- **Open source contributors** who made this possible

---

## 📞 Support

- **Documentation**: [Features Guide](FEATURES_AND_USAGE_GUIDE.md)
- **Issues**: [GitHub Issues](https://github.com/0xp0p3ye/cnc/issues)
- **Discussions**: [GitHub Discussions](https://github.com/0xp0p3ye/cnc/discussions)
- **Email**: [Contact Us](mailto:support@connectconquer.com)

---

<div align="center">

**⭐ Star this repository if you found it helpful!**

[![GitHub stars](https://img.shields.io/github/stars/0xp0p3ye/cnc?style=social)](https://github.com/0xp0p3ye/cnc/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/0xp0p3ye/cnc?style=social)](https://github.com/0xp0p3ye/cnc/network)

Made with ❤️ by the Connect & Conquer Team

</div>
