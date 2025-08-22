# Job Tailor Platform

*AI-powered resume and cover letter tailoring platform. Built with a modern microservices architecture and deployed on [otter-verse.com](https://otter-verse.com).*

## Live Demos
- **Web App**: [job-tailor.otter-verse.com](https://job-tailor.otter-verse.com) (*Coming Soon*)
- **API**: [otter-verse.com/api/job-tailor](https://otter-verse.com/api/job-tailor) (*Coming Soon*)

## ✨ Features
- **AI-Powered Analysis** - Deep analysis of job descriptions using DeepSeek AI
- **Tailored Resumes** - Customize your CV for each specific job application
- **Smart Cover Letters** - Generate personalized cover letter drafts in seconds
- **Developer CLI** - Command-line interface for quick automation
- **Browser Extension** - One-click tailoring directly from job sites (*Coming Soon*)
- **Interactive Editor** - Drag & drop CV customization (*Coming Soon*)

## Architecture Overview
Multi-service Dockerized platform built with modern best practices:
- **Frontend**: Next.js 14 with TypeScript and Tailwind CSS
- **Backend**: Node.js microservices with Express and TypeScript  
- **AI**: DeepSeek API integration
- **Infrastructure**: Docker, Docker Compose, Nginx reverse proxy
- **Deployment**: Full containerized deployment on otter-verse.com

## 🛠️ Quick Start

### Prerequisites
- Docker & Docker Compose
- DeepSeek API key

### Local Development
```bash
# Clone and setup
git clone https://github.com/gtsa/job-tailor-platform
cd job-tailor-platform

# Start all services
docker-compose up

# Access the application
# Web Frontend: http://localhost:3000
# API: http://localhost:3001
```

### Production Deployment
```bash
# Deploy to otter-verse.com
docker-compose -f docker-compose.prod.yml up -d
```

## 📖 Documentation
- [Architecture Decisions](./docs/ARCHITECTURE.md) - Technical design and rationale
- [Development Roadmap](./docs/ROADMAP.md) - Detailed timeline and features
- [API Reference](./docs/API.md) - Complete API documentation
- [Development Philosophy](./docs/DEVELOPMENT_PHILOSOPHY.md) - Our MVP + iterative approach

## 🎯 Current Status: Phase 1 Development
We're currently building the core platform:
- ✅ Project architecture designed
- 🚧 Job Analyzer API implementation
- 🚧 CLI tool (calls the API)
- 🚧 Web Frontend development  
- 🚧 Docker deployment pipeline

## Why Job Tailor?
As job seekers ourselves, we experienced the pain of manually customizing application materials for each position. Job Tailor automates this tedious process using AI, saving hours per application while improving quality and relevance.

## Contributing
This project follows an **iterative MVP approach** with development in concentric circles. Each service is developed as an independent, Dockerized component.

See our [Development Philosophy](./docs/DEVELOPMENT_PHILOSOPHY.md) for more details on our approach.

## License
This project is currently licensed for non-commercial use. For commercial licensing and full terms and conditions, see [LICENSE](LICENSE) file for full terms and conditions.

---

**Built with ❤️ by George Tsagiannis | [gtsa](https://github.com/gtsa)**S