# System Architecture

## Multi-Service Design

```
job-tailor.otter-verse.com          # Web Frontend (Next.js)
otter-verse.com/api/job-tailor      # Job Analyzer API (Node.js/TS)
                                   # Future: extension-backend, cv-editor
```

## Technology Choices

### Why Node.js/TypeScript?
- Full-stack type safety
- Unified language across services
- Excellent AI/API integration support

### Why Docker?
- Consistent environments
- Easy otter-verse.com deployment  
- Microservices isolation
- Portfolio demonstration value

### Why Multi-Service?
- **job-analyzer-api**: heavy AI/LLM processing, can scale separately
- **web-frontend**: UI-focused, ships often
- **browser-extension (future)**: runs in a different runtime, consumes the same API
- **cv-editor (future)**: richer, interactive UI, nice to keep separate from the main web app

