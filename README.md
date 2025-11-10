# npm-docker-basic

Simple Express.js API ready for npm package publishing and Docker image builds.

## 🎯 Purpose

This repository serves as a starting point for:
- Setting up npm package publishing to a registry
- Building and pushing Docker images
- Adding GitHub Actions workflows for automation

## 🚀 Quick Start

### Local Development

```bash
# Install dependencies
npm install

# Run the application
npm start

# Run tests
npm test
```

The API will be available at `http://localhost:3000`

### Using Docker

```bash
# Build the image
docker build -t npm-docker-example .

# Run the container
docker run -p 3000:3000 npm-docker-example
```

## 📡 API Endpoints

- `GET /health` - Health check endpoint
- `GET /api/hello?name=YourName` - Hello endpoint with optional name parameter
- `GET /api/info` - Service information

## 🔄 GitHub Actions Workflows

This repository does NOT include GitHub Actions workflows yet. This is intentional to allow you to:
- Set up CI/CD from scratch
- Learn the process of adding automation
- Configure registry integration step-by-step

## 📦 Package Information

- **Package Name:** `@frog-genai/npm-docker-example`
- **Registry:** npm (default)
- **Access:** Public

## 🐳 Docker Image

- **Base Image:** `node:18-alpine`
- **Exposed Port:** 3000
- **Health Check:** Included

## 🧪 Testing

Run the test suite:

```bash
npm test
```

## 📝 License

MIT

