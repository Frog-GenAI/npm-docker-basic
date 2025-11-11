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
# Build the image (pulls base image from JFrog Fly)
docker build -t npm-docker-example .

# Tag for JFrog Fly registry
docker tag npm-docker-example yaronl55.jfrog.io/docker/npm-docker-example:latest

# Push to JFrog Fly (requires authentication via JFrog Fly Desktop app)
docker push yaronl55.jfrog.io/docker/npm-docker-example:latest

# Run the container
docker run -p 3000:3000 npm-docker-example
```

**Note:** Docker authentication is handled automatically by the JFrog Fly Desktop app for local development.

## 📡 API Endpoints

- `GET /health` - Health check endpoint
- `GET /api/hello?name=YourName` - Hello endpoint with optional name parameter
- `GET /api/info` - Service information

## 🔄 GitHub Actions Workflows

This repository includes two automated workflows that integrate with **JFrog Fly**:

### 1. NPM Publish Workflow (`npm-publish.yml`)
- **Triggers:** On push to `main` branch or manual dispatch
- **Authentication:** OIDC (no tokens required!)
- **Steps:**
  - Checkout code
  - Setup Node.js 18
  - Setup JFrog Fly with OIDC
  - Configure npm for Fly registry
  - Install dependencies from Fly
  - Run tests
  - Publish package to JFrog Fly npm registry

### 2. Docker Build & Push Workflow (`docker-publish.yml`)
- **Triggers:** On push to `main` branch or manual dispatch
- **Authentication:** OIDC (no tokens required!)
- **Steps:**
  - Checkout code
  - Setup JFrog Fly with OIDC
  - Configure Docker for Fly registry
  - Build Docker image (pulls base image from Fly)
  - Tag with commit SHA and `latest`
  - Push images to JFrog Fly Docker registry

Both workflows use **OIDC authentication** for secure, token-free integration with JFrog Fly.

## 📦 Package Information

- **Package Name:** `@frog-genai/npm-docker-example`
- **Registry:** JFrog Fly (`https://yaronl55.jfrog.io`)
- **Access:** Public

## 🐳 Docker Image

- **Base Image:** `yaronl55.jfrog.io/docker/node:18-alpine` (via JFrog Fly)
- **Image Name:** `yaronl55.jfrog.io/docker/npm-docker-example`
- **Exposed Port:** 3000
- **Health Check:** Included
- **Registry:** JFrog Fly

## 🧪 Testing

Run the test suite:

```bash
npm test
```

## 📝 License

MIT

