# ExamPortal - Online Examination System

A comprehensive full-stack web application for conducting online examinations with Spring Boot backend and Angular frontend.

## 🚀 Project Overview

ExamPortal is a modern online examination platform that allows administrators to create and manage quizzes while users can take exams and view their results. The system features role-based authentication, comprehensive quiz management, and a responsive user interface.

## 📁 Project Structure

```
ExamPortal/
├── ExamPortal-master/          # Spring Boot Backend
│   ├── MySpring_Boot_aa31_ExamPortal_Project_iii/
│   ├── Exam Portal.postman_collection.json
│   └── README.md
├── ExamPortalAngularGUI-main/  # Angular Frontend
│   ├── src/
│   ├── package.json
│   └── angular.json
└── README.md                   # This file
```

## 🛠️ Technology Stack

### Backend (Spring Boot)
- **Java 8+** - Core programming language
- **Spring Boot** - Application framework
- **Spring Security** - Authentication and authorization
- **Hibernate** - ORM for database operations
- **MySQL** - Database management
- **Maven** - Dependency management

### Frontend (Angular)
- **Angular** - Frontend framework
- **Angular Material** - UI component library
- **TypeScript** - Type-safe JavaScript
- **Node.js** - JavaScript runtime
- **HTML/CSS** - Markup and styling

## ✨ Features

### Admin Features
- ✅ Create and manage quiz categories
- ✅ Create, edit, and delete quizzes
- ✅ Add and manage questions for each quiz
- ✅ Activate/deactivate quizzes
- ✅ View user results and statistics
- ✅ User management

### User Features
- ✅ User registration and authentication
- ✅ Browse available quizzes
- ✅ Take examinations with timer
- ✅ View detailed results and scores
- ✅ Exam history tracking

## 🚀 Quick Start

### Prerequisites
- Java JDK 8+
- Node.js v16.17.1 or higher
- MySQL 5.7+
- Eclipse EE or Spring Tool Suite (for backend)
- Visual Studio Code (for frontend)

### Backend Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/chaitanya938/ExamPortal.git
   cd ExamPortal/ExamPortal-master
   ```

2. **Database Configuration**
   ```sql
   CREATE DATABASE examportal;
   ```

3. **Configure Application Properties**
   - Open `src/main/resources/application.properties`
   - Update database URL, username, and password:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/examportal?serverTimezone=UTC
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   ```

4. **Run the Backend**
   - Import the project in Eclipse EE or Spring Tool Suite
   - Run the main application class
   - Backend will start on `http://localhost:8080`

### Frontend Setup

1. **Navigate to Frontend Directory**
   ```bash
   cd ../ExamPortalAngularGUI-main
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Run the Frontend**
   ```bash
   ng serve
   ```

4. **Access the Application**
   - Open `http://localhost:4200` in your browser
   - Login with admin credentials or register as a new user

## 📊 API Documentation

The project includes a Postman collection (`Exam Portal.postman_collection.json`) with all available APIs for testing and documentation.

## 🔧 Configuration

### Database Schema
The application automatically creates the following tables:
- `users` - User authentication and profiles
- `categories` - Quiz categories
- `quizzes` - Quiz information and metadata
- `questions` - Quiz questions and options
- `answers` - User submitted answers
- `results` - Exam results and scores

### Security Configuration
- JWT-based authentication
- Role-based access control (ADMIN/USER)
- Password encryption with BCrypt
- CORS configuration for frontend integration

## 🎯 Default Credentials

### Admin User
- **Username**: admin
- **Password**: admin

*(You can create new users through the registration interface)*

## 📸 Screenshots

### Backend API Structure
![Backend Structure](ExamPortal-master/a11.png)
![Backend Structure 2](ExamPortal-master/a12.png)

### Frontend Interface
![Home Page](ExamPortalAngularGUI-main/a1.png)
![Login Page](ExamPortalAngularGUI-main/a2.png)
![Dashboard](ExamPortalAngularGUI-main/a3.png)
*Additional screenshots available in the respective directories*

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👥 Authors

- **Chaitanya** - *Project Owner* - [GitHub Profile](https://github.com/chaitanya938)
- **Swapnil Bamble** - *Original Creator*

## 📞 Support

For any queries or support, please create an issue in the GitHub repository or contact at [your-email@example.com].

---

⭐ If this project helped you, please give it a star!
