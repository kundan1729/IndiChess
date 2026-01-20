# 🎯 IndiChess

[![Java](https://img.shields.io/badge/Java-17-orange)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.0+-green)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18+-blue)](https://reactjs.org/)
[![WebSocket](https://img.shields.io/badge/WebSocket-Enabled-yellow)](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets)
[![License](https://img.shields.io/badge/License-MIT-red)](LICENSE)

> A modern, real-time chess application built with Spring Boot and React, featuring Indian-themed design and multiplayer gameplay.

## ✨ Features

- 🎮 **Real-time Multiplayer Chess**: Play chess with friends in real-time using WebSocket connections
- 👥 **Matchmaking System**: Find opponents quickly with our intelligent matchmaking
- 💬 **In-game Chat**: Communicate with your opponent during games
- 📊 **Game Analysis**: Review your games with move history and analysis
- 🏆 **Rating System**: Track your progress with an ELO-based rating system
- 🎨 **Beautiful UI**: Modern, responsive design with Indian cultural elements
- 🔐 **Secure Authentication**: JWT-based user authentication and authorization
- 📱 **Responsive Design**: Works seamlessly on desktop and mobile devices

## 🛠️ Tech Stack

### Backend
- **Java 17** - Primary programming language
- **Spring Boot 3.0+** - Framework for building the REST API
- **Spring Security** - Authentication and authorization
- **Spring WebSocket** - Real-time communication
- **JPA/Hibernate** - Database ORM
- **H2/MySQL** - Database (configurable)

### Frontend
- **React 18+** - UI library
- **JavaScript** - Programming language
- **CSS3** - Styling
- **WebSocket** - Real-time updates

### DevOps
- **Maven** - Build tool
- **Git** - Version control

## 📋 Prerequisites

Before running this application, make sure you have the following installed:

- **Java 17** or higher
- **Node.js 16+** and **npm**
- **Maven 3.6+**
- **Git**

## 🚀 Installation

### Backend Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/kundan1729/IndiChess.git
   cd IndiChess
   ```

2. **Build the backend**
   ```bash
   mvn clean install
   ```

3. **Configure the database** (optional)
   - By default, the application uses H2 in-memory database
   - For production, update `src/main/resources/application.properties` with your database configuration

### Frontend Setup

1. **Navigate to the frontend directory**
   ```bash
   cd indichessfrontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Build the frontend**
   ```bash
   npm run build
   ```

## 🎮 Running the Application

### Development Mode

1. **Start the backend server**
   ```bash
   mvn spring-boot:run
   ```
   The backend will start on `http://localhost:8080`

2. **Start the frontend (in a new terminal)**
   ```bash
   cd indichessfrontend
   npm start
   ```
   The frontend will start on `http://localhost:3000`

### Production Mode

1. **Build and run the complete application**
   ```bash
   # Build frontend
   cd indichessfrontend
   npm run build

   # Start backend (serves frontend statically)
   cd ..
   mvn spring-boot:run
   ```

2. **Access the application**
   Open your browser and navigate to `http://localhost:8080`

## 🎯 Usage

1. **Register/Login**: Create an account or log in with existing credentials
2. **Find a Match**: Use the matchmaking system to find an opponent
3. **Play Chess**: Make moves on the board, chat with your opponent
4. **View History**: Check your game history and ratings in your profile

## 🏗️ Project Structure

```
IndiChess/
├── src/main/java/com/IndiChess/     # Backend Java code
│   ├── Controller/                  # REST and WebSocket controllers
│   ├── Model/                       # JPA entities
│   ├── Repository/                  # Data access layer
│   ├── Service/                     # Business logic
│   ├── Security/                    # Authentication & authorization
│   └── Config/                      # Configuration classes
├── src/main/resources/              # Application properties
├── indichessfrontend/               # React frontend
│   ├── src/
│   │   ├── components/              # React components
│   │   ├── pages/                   # Page components
│   │   └── App.js                   # Main app component
│   └── public/                      # Static assets
├── target/                          # Maven build output
└── pom.xml                          # Maven configuration
```

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow Java naming conventions
- Write unit tests for new features
- Update documentation as needed
- Ensure code passes all tests before submitting

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Contact

- **Author**: Kundan Kumar
- **GitHub**: [@kundan1729](https://github.com/kundan1729)
- **Project Link**: [https://github.com/kundan1729/IndiChess](https://github.com/kundan1729/IndiChess)

## 🙏 Acknowledgments

- Chess piece designs inspired by traditional Indian art
- Special thanks to the Spring Boot and React communities
- Icons from [React Icons](https://react-icons.github.io/react-icons/)

---

⭐ **Star this repo** if you found it helpful!