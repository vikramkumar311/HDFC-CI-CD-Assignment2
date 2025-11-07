# MERN CI/CD Pipeline with GitHub Actions & Docker Hub

This project demonstrates a complete CI/CD pipeline for a MERN (Node.js + Express) backend application using GitHub Actions and Docker Hub.

## 🚀 Features

- **Express.js API** with multiple endpoints
- **Automated CI/CD Pipeline** using GitHub Actions
- **Docker containerization** with multi-platform builds
- **Automated testing** with Jest
- **Health checks** for monitoring
- **Docker Hub integration** for image registry

## 📋 API Endpoints

- `GET /` - Welcome message and application info
- `GET /health` - Health check endpoint with uptime
- `GET /api/users` - Mock users data

## 🐳 Docker

### Build and Run Locally

```bash
# Build the Docker image
docker build -t mern-cicd-app .

# Run the container
docker run -p 3000:3000 mern-cicd-app
```

### Pull from Docker Hub

```bash
# Pull the latest image
docker pull [DOCKER_HUB_USERNAME]/mern-cicd-app:latest

# Run the pulled image
docker run -p 3000:3000 [DOCKER_HUB_USERNAME]/mern-cicd-app:latest
```

## 🔧 Local Development

### Prerequisites
- Node.js 18+
- npm or yarn

### Setup

```bash
# Install dependencies
npm install

# Run the application
npm start

# Run in development mode
npm run dev

# Run tests
npm test

# Run tests in watch mode
npm run test:watch
```

## 🚦 CI/CD Pipeline

The GitHub Actions workflow automatically:

1. **Tests** the application on every push/PR
2. **Builds** Docker image for main branch pushes
3. **Pushes** to Docker Hub with multiple tags
4. **Supports** multi-platform builds (linux/amd64, linux/arm64)

### Workflow Triggers
- Push to `main` or `master` branch
- Pull requests to `main` or `master` branch

### Required Secrets
Set these in your GitHub repository settings:
- `DOCKER_HUB_USERNAME` - Your Docker Hub username
- `DOCKER_HUB_ACCESS_TOKEN` - Your Docker Hub access token

## 📁 Project Structure

```
├── .github/
│   └── workflows/
│       └── docker-image.yml     # CI/CD workflow
├── test/
│   └── app.test.js             # Jest tests
├── .dockerignore               # Docker ignore file
├── Dockerfile                  # Docker configuration
├── healthcheck.js              # Health check script
├── index.js                    # Main application
├── package.json                # Node.js dependencies
└── README.md                   # This file
```

## 🏥 Health Check

The application includes a health check endpoint at `/health` and a Docker health check that runs every 30 seconds.

## 🧪 Testing

The project includes comprehensive tests using Jest and Supertest:

```bash
npm test
```

Tests cover:
- API endpoint responses
- Health check functionality
- Error handling

## 🔗 Links

- **GitHub Repository**: [Your Repository URL]
- **Docker Hub**: [Your Docker Hub Repository URL]

## 📸 Screenshots

[Include screenshots of successful GitHub Actions workflow execution]

## 🛠️ Built With

- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **Jest** - Testing framework
- **Docker** - Containerization
- **GitHub Actions** - CI/CD pipeline
- **Docker Hub** - Container registry

## 📝 Assignment Requirements ✅

- [x] Simple backend application with Express API
- [x] Dockerfile for containerization
- [x] GitHub repository with proper .dockerignore
- [x] GitHub Actions workflow for CI/CD
- [x] Docker Hub integration
- [x] Automated testing
- [x] Multi-platform Docker builds
- [x] Proper documentation
