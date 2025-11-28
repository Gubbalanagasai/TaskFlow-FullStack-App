# TaskFlow - Full Stack Task Management Application

![Node.js](https://img.shields.io/badge/Node.js-18.x-green.svg)
![React](https://img.shields.io/badge/React-18.x-blue.svg)
![MongoDB](https://img.shields.io/badge/MongoDB-6.x-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)

## 📋 Overview

TaskFlow is a modern, full-stack task management application designed for teams and individuals to organize, track, and collaborate on tasks efficiently. Built with the MERN stack (MongoDB, Express, React, Node.js) and containerized with Docker for seamless deployment.

## ✨ Key Features

### Backend (Node.js/Express)
- **RESTful API** - Well-structured endpoints for all operations
- **Authentication** - JWT-based user authentication
- **Database Integration** - MongoDB with Mongoose ODM
- **Validation** - Input validation and error handling
- **Real-time Updates** - WebSocket integration for live updates
- **Rate Limiting** - API rate limiting for security

### Frontend (React)
- **Responsive Design** - Works on desktop, tablet, and mobile
- **Modern UI** - Built with Tailwind CSS or Material-UI
- **State Management** - Redux or Context API
- **Real-time Notifications** - Socket.io integration
- **Dark Mode Support** - Theme switcher included
- **Progressive Web App** - Installable and works offline

### Database (MongoDB)
- **User Collections** - User profiles and authentication
- **Task Collections** - Task data with timestamps
- **Team Collections** - Team management and collaboration
- **Activity Logging** - Track all changes

### DevOps
- **Docker Containerization** - Docker and Docker Compose
- **Environment Configuration** - .env file support
- **Production Ready** - Optimized builds

## 🏗️ Project Architecture

```
TaskFlow-FullStack-App/
├── server/                      # Backend (Node.js/Express)
│   ├── config/                  # Configuration files
│   ├── controllers/             # Route controllers
│   ├── models/                  # Mongoose schemas
│   ├── routes/                  # API routes
│   ├── middleware/              # Custom middleware
│   ├── utils/                   # Utility functions
│   ├── .env                     # Environment variables
│   ├── server.js                # Express server
│   ├── package.json             # Dependencies
│   └── Dockerfile               # Docker configuration
├── client/                      # Frontend (React)
│   ├── public/                  # Static files
│   ├── src/
│   │   ├── components/          # Reusable components
│   │   ├── pages/               # Page components
│   │   ├── redux/               # Redux store
│   │   ├── hooks/               # Custom hooks
│   │   ├── services/            # API services
│   │   ├── utils/               # Utility functions
│   │   ├── App.jsx              # Main App component
│   │   └── index.js             # Entry point
│   ├── .env                     # Frontend environment variables
│   ├── package.json             # Dependencies
│   └── Dockerfile               # Docker configuration
├── docker-compose.yml           # Docker Compose configuration
├── .gitignore                   # Git ignore file
├── README.md                    # This file
└── LICENSE                      # MIT License
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18.x or higher
- MongoDB 6.x or higher
- Docker (optional)
- npm or yarn

### Installation

#### Using Docker (Recommended)
```bash
# Clone the repository
git clone https://github.com/Gubbalanagasai/TaskFlow-FullStack-App.git
cd TaskFlow-FullStack-App

# Build and run with Docker Compose
docker-compose up --build

# Access the application
# Frontend: http://localhost:3000
# API: http://localhost:5000
```

#### Manual Installation
```bash
# Backend setup
cd server
npm install

# Create .env file
cp .env.example .env

# Update .env with your MongoDB URI and JWT secret
# Start backend server
npm run dev

# In another terminal, setup frontend
cd client
npm install
npm start
```

## 📚 API Documentation

### Authentication Endpoints
```
POST   /api/auth/register   - Register new user
POST   /api/auth/login      - Login user
POST   /api/auth/logout     - Logout user
GET    /api/auth/profile    - Get user profile
```

### Task Endpoints
```
GET    /api/tasks           - Get all tasks
POST   /api/tasks           - Create new task
GET    /api/tasks/:id       - Get task by ID
PUT    /api/tasks/:id       - Update task
DELETE /api/tasks/:id       - Delete task
```

### Team Endpoints
```
GET    /api/teams           - Get all teams
POST   /api/teams           - Create new team
GET    /api/teams/:id       - Get team by ID
PUT    /api/teams/:id       - Update team
DELETE /api/teams/:id       - Delete team
```

## 🛠️ Technology Stack

| Layer | Technology | Version |
|-------|-----------|----------|
| Frontend | React | 18.x |
| Backend | Node.js + Express | 18.x / 4.x |
| Database | MongoDB | 6.x |
| ODM | Mongoose | 7.x |
| Authentication | JWT | - |
| Real-time | Socket.io | 4.x |
| Containerization | Docker | Latest |
| Styling | Tailwind CSS | 3.x |
| State | Redux Toolkit | 1.x |

## 💻 Usage Examples

### Create a Task
```javascript
const createTask = async (title, description) => {
  const response = await fetch('/api/tasks', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ title, description })
  });
  return response.json();
};
```

### Update Task Status
```javascript
const updateTaskStatus = async (taskId, status) => {
  const response = await fetch(`/api/tasks/${taskId}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ status })
  });
  return response.json();
};
```

### Real-time Task Updates
```javascript
import io from 'socket.io-client';

const socket = io('http://localhost:5000');
socket.on('taskUpdated', (task) => {
  console.log('Task updated:', task);
});
```

## 📦 Environment Variables

### Server (.env)
```
MONGODB_URI=mongodb://localhost:27017/taskflow
JWT_SECRET=your_jwt_secret_here
NODE_ENV=development
PORT=5000
```

### Client (.env)
```
REACT_APP_API_URL=http://localhost:5000
REACT_APP_SOCKET_URL=http://localhost:5000
```

## 🧪 Testing

```bash
# Backend tests
cd server
npm test

# Frontend tests
cd client
npm test
```

## 🐳 Docker Deployment

### Build Images
```bash
docker-compose build
```

### Run Containers
```bash
docker-compose up
```

### Stop Containers
```bash
docker-compose down
```

## 📱 Features in Detail

### Task Management
- Create, read, update, delete tasks
- Set due dates and priorities
- Assign tasks to team members
- Add subtasks and dependencies
- Task filtering and sorting
- Search functionality

### Team Collaboration
- Create and manage teams
- Add team members
- Role-based access control
- Share tasks with team
- Comments and discussions
- Activity tracking

### User Interface
- Dashboard with task overview
- Task board (Kanban style)
- Calendar view
- List view
- Dark/Light theme
- Mobile responsive design

## 🔐 Security Features

- JWT authentication
- Password hashing (bcryptjs)
- CORS enabled
- Rate limiting
- Input validation
- XSS protection
- CSRF protection
- Secure headers (Helmet.js)

## 📈 Performance Optimization

- Code splitting
- Lazy loading
- Image optimization
- Caching strategies
- Database indexing
- CDN integration ready

## 🚢 Deployment

### Production Checklist
- [ ] Update environment variables
- [ ] Enable HTTPS
- [ ] Set up database backups
- [ ] Configure logging
- [ ] Set up monitoring
- [ ] Enable rate limiting
- [ ] Test error handling
- [ ] Setup CI/CD pipeline

### Deployment Platforms
- Heroku
- AWS (EC2, ECS, Elastic Beanstalk)
- Google Cloud Platform
- DigitalOcean
- Vercel (Frontend)
- MongoDB Atlas

## 📚 Learning Resources

- [Node.js Documentation](https://nodejs.org/en/docs/)
- [Express Guide](https://expressjs.com/)
- [React Documentation](https://react.dev)
- [MongoDB Manual](https://docs.mongodb.com/manual/)
- [Docker Documentation](https://docs.docker.com/)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## 📝 Git Workflow

```bash
# Create feature branch
git checkout -b feature/amazing-feature

# Make changes and commit
git commit -m 'Add amazing feature'

# Push to fork
git push origin feature/amazing-feature

# Create Pull Request
```

## 🐛 Troubleshooting

### MongoDB Connection Error
- Verify MongoDB is running
- Check connection string in .env
- Ensure network access is allowed

### Frontend Not Loading
- Check if backend is running
- Clear browser cache
- Check console for errors

### WebSocket Connection Failed
- Verify Socket.io is initialized
- Check CORS settings
- Ensure ports are accessible

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👨‍💻 Author

**Gubbala Nagasai**
- GitHub: [@Gubbalanagasai](https://github.com/Gubbalanagasai)
- Portfolio: [Your Portfolio Link]

## 🙏 Acknowledgments

- Community for feedback and support
- Open source libraries and tools
- Contributors and testers

## 📞 Support

For support, email: nagasai@example.com or open an issue on GitHub.

---

**Made with ❤️ by Gubbala Nagasai**
