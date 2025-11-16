# AI Studio Showcase - Project Documentation

**Last Updated:** November 2025
**Repository:** sphilius/aistudio-showcase
**Current Branch:** `claude/add-project-documentation-018UsoyXckMxKDLgLGtnRcqy`

---

## Project Overview

The **AI Studio Showcase** is a professional, open-source collection of 13 interactive web applications that demonstrate practical applications of Google's **Gemini AI model**. This is a forked and enhanced version of Google's original repository, maintained to include additional infrastructure improvements, security enhancements, and deployment optimizations.

### Core Purpose
- Showcase real-world use cases for Gemini AI integration
- Provide developers with well-engineered reference implementations
- Enable easy deployment to production (Google Cloud Run)
- Demonstrate best practices in AI-powered web applications

---

## What's Been Done

### ✅ Completed Features & Infrastructure

#### 1. **Proxy Server Infrastructure** (Major Achievement)
- Built a full Node.js/Express proxy server for secure API communication
- **Streaming WebSocket support** for real-time AI responses
- **Rate limiting** (100 requests per 15 minutes per IP) to prevent abuse
- **Security features**: API key never exposed in frontend code
- Header filtering with allowlist system for security
- Supports both HTTP and WebSocket protocols
- Production-ready with Docker support

#### 2. **Security Hardening** (Recent Work - Last 10 commits)
- ✅ Added proxy header allowlist (2b225db)
- ✅ Cleaned up logging and errors (2b225db)
- ✅ Fixed accurate logging (451365f)
- ✅ Configured rate-limiter for reverse-proxy IPs (661fd3e)
- ✅ Fixed WebSocket interceptor issues (8a22dfe)
- ✅ Support for GET requests with empty bodies (bb0e95c)

#### 3. **Deployment Infrastructure**
- ✅ Docker support with multiple variants:
  - `Dockerfile`: Standard deployment
  - `dockerfile.abiu`: Optimized for CI/CD with minimal image size
- ✅ Google Cloud Run integration with secret management
- ✅ Environment variable support (GEMINI_API_KEY and API_KEY variants)
- ✅ Graceful fallback when API key is missing (proxy functionality disabled but server still serves apps)

#### 4. **13 Showcase Applications**
All fully implemented and functional:
1. **Flashcard Maker** - AI-generated learning flashcards
2. **Gemini 95** - Retro 90s desktop UI experience
3. **Gemini Co-Drawing** - Collaborative AI-assisted drawing
4. **Magical GIF Maker** - Convert text prompts to animated doodles
5. **Image to Code** - Transform images to p5.js sketches
6. **Maps Explorer** - AI-powered location exploration
7. **Maps Planner** - AI-assisted trip planning
8. **p5js Playground** - Interactive creative coding partner
9. **PDF Summary** - Extract insights from documents
10. **Spatial Understanding** - AI object/spatial detection with bounding boxes
11. **Tiny Cats Explainer** - Educational storytelling with AI
12. **Video Toys** - Interactive learning from YouTube videos
13. **Server Proxy** - Secure backend for API communication

#### 5. **Code Quality & Standards**
- ✅ TypeScript throughout for type safety
- ✅ React with modern hooks and context patterns
- ✅ Proper error handling and logging
- ✅ Apache 2.0 licensing
- ✅ Contributing guidelines with CLA requirements
- ✅ Clean commit history with descriptive messages

---

## What's Worked Well

### ✅ Successful Aspects

1. **Proxy Architecture**
   - Clean separation of concerns (API key never exposed to frontend)
   - Robust WebSocket streaming for real-time responses
   - Rate limiting prevents abuse without breaking legitimate use cases
   - Header filtering provides security without overly restricting functionality

2. **Deployment Story**
   - One-command deployment to Google Cloud Run
   - Secret management integrated with gcloud CLI
   - Docker containers ensure consistency across environments
   - Graceful degradation when API key is missing

3. **Security Implementation**
   - API keys managed server-side only
   - CORS properly handled
   - Rate limiting with configurable limits
   - Header allowlist approach (secure by default)
   - Environment variable isolation

4. **Code Organization**
   - Modular application structure (each app is self-contained)
   - Consistent TypeScript/React patterns
   - Clear metadata.json configuration for each app
   - Minimal dependencies to reduce attack surface

5. **Development Experience**
   - Nodemon for hot-reloading during development
   - Clear README documentation for proxy server
   - Multiple deployment options (Cloud Run, Docker, local)
   - Support for proxyless deployments

---

## What Hasn't Worked / Known Issues

### ⚠️ Potential Issues & Limitations

1. **Documentation Gaps**
   - ⚠️ Main README.md is minimal (just title "Google AI Studio Showcase Apps")
   - ⚠️ No individual app documentation explaining each showcase
   - ⚠️ Limited architecture documentation for new developers
   - ⚠️ No CLAUDE.md file existed (being added now)

2. **Frontend Build Process**
   - ⚠️ Some apps use CDN-based imports (esm.sh) instead of bundled builds
   - ⚠️ No formal build step documented for frontend
   - ⚠️ Unclear how to modify and rebuild individual apps

3. **Testing Infrastructure**
   - ⚠️ No automated tests visible in repository
   - ⚠️ No E2E testing setup documented
   - ⚠️ No unit test examples

4. **Error Handling Edge Cases**
   - ⚠️ WebSocket reconnection logic could be more robust
   - ⚠️ Streaming response error handling may need improvement
   - ⚠️ Network timeout handling for large file uploads

5. **Rate Limiting Considerations**
   - ⚠️ 100 requests/15min may be too restrictive for some use cases
   - ⚠️ No dynamic rate limiting based on user tier
   - ⚠️ IP-based rate limiting can block multiple users behind NAT

6. **Monitoring & Observability**
   - ⚠️ No built-in metrics collection
   - ⚠️ Limited logging in production
   - ⚠️ No health checks or status endpoints
   - ⚠️ Error tracking not integrated

7. **Frontend Type Safety**
   - ⚠️ Some applications may have incomplete TypeScript coverage
   - ⚠️ No strict mode enforced across all apps

---

## What's Next to Do

### 📋 Recommended Next Steps

#### High Priority
1. **Complete Project Documentation** (IN PROGRESS)
   - [ ] Expand main README.md with setup instructions and feature overview
   - [ ] Create per-app documentation (one doc per showcase application)
   - [ ] Document the architecture with diagrams
   - [ ] Add troubleshooting guide
   - [ ] Create developer setup guide

2. **Improve Frontend Build & Development**
   - [ ] Add formalized build step for all applications
   - [ ] Create shared build configuration (vite or webpack)
   - [ ] Document how to develop individual apps
   - [ ] Set up dev server with hot module reloading

3. **Add Testing Infrastructure**
   - [ ] Set up unit test framework (Jest or Vitest)
   - [ ] Create E2E tests for critical user flows
   - [ ] Test proxy server endpoints
   - [ ] Add test coverage reporting

#### Medium Priority
4. **Enhance Proxy Server**
   - [ ] Add health check endpoint (`/health`)
   - [ ] Implement structured logging (JSON format)
   - [ ] Add request tracing/correlation IDs
   - [ ] Create monitoring dashboard
   - [ ] Add detailed error responses
   - [ ] Implement request timeouts
   - [ ] Add support for request body streaming for large uploads

5. **Improve Error Handling**
   - [ ] Add comprehensive error recovery
   - [ ] Implement exponential backoff for retries
   - [ ] Add user-friendly error messages
   - [ ] Create error documentation/guide

6. **Security & Performance**
   - [ ] Add request validation/sanitization
   - [ ] Implement CSRF protection if needed
   - [ ] Add API versioning strategy
   - [ ] Performance profiling and optimization
   - [ ] Add caching strategy for responses

#### Lower Priority
7. **Developer Tools**
   - [ ] Create CLI tool for app scaffolding
   - [ ] Add local development docker-compose setup
   - [ ] Create contribution templates
   - [ ] Add code quality tools (ESLint, Prettier)
   - [ ] Set up automated code review

8. **Additional Features**
   - [ ] Add user authentication/session management (if needed)
   - [ ] Implement usage analytics
   - [ ] Add A/B testing framework
   - [ ] Create app versioning system
   - [ ] Add internationalization (i18n) support

---

## Technical Architecture

### High-Level Architecture
```
┌─────────────────────────────────────────────────────────┐
│  Browser (Client)                                       │
│  - 13 Showcase Applications (React + TypeScript)        │
│  - Each with own UI and state management               │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  Express.js Proxy Server (Node.js)                      │
│  - HTTP API forwarding with header filtering           │
│  - WebSocket streaming for real-time responses         │
│  - Rate limiting (100 req/15min per IP)               │
│  - CORS handling                                        │
│  - Static file serving                                 │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  Google Gemini API                                      │
│  - generativelanguage.googleapis.com                   │
│  - gemini-2.0-flash-exp model                          │
└─────────────────────────────────────────────────────────┘
```

### Technology Stack

**Frontend:**
- React 19.0.0 with TypeScript
- Tailwind CSS 4.1.2
- Lucide React icons
- p5.js (for creative applications)
- Canvas API (drawing/graphics)
- Google Maps API (location apps)

**Backend:**
- Node.js with Express.js 4.18.2
- WebSocket (ws) for streaming
- Axios for HTTP requests
- express-rate-limit for rate limiting
- dotenv for configuration

**DevOps:**
- Docker (multi-stage builds)
- Google Cloud Run
- Google Cloud Secrets
- GitHub for version control

### Key Files & Directories

```
aistudio-showcase/
├── CLAUDE.md                          ← This file
├── CONTRIBUTING.md                    ← Contribution guidelines
├── LICENSE                            ← Apache 2.0
├── README.md                          ← Main project readme (minimal)
├── src/
│   ├── flashcard_maker/              ← Educational flashcards
│   ├── gemini_95/                    ← Retro 90s UI
│   ├── gemini_co_drawing/            ← Collaborative drawing
│   ├── gif_maker/                    ← Doodle animator
│   ├── image_to_code/                ← Image → p5.js converter
│   ├── maps_explorer/                ← Location exploration
│   ├── maps_planner/                 ← Trip planner
│   ├── p5js_playground/              ← Creative coding partner
│   ├── pdf_summary/                  ← Document analyzer
│   ├── spatial_understanding/        ← Object detection
│   ├── tiny_cats/                    ← Educational storyteller
│   ├── video_toys/                   ← YouTube learning
│   └── server_proxy/                 ← API proxy server
│       ├── Dockerfile                ← Standard deployment
│       ├── dockerfile.abiu           ← CI/CD optimized
│       ├── README.md                 ← Proxy documentation
│       └── server/
│           ├── server.js             ← Main proxy logic
│           ├── package.json
│           └── public/               ← Static files
```

---

## Getting Started / Development Guide

### Prerequisites
- Node.js 18+
- Gemini API key (from Google AI Studio)
- Google Cloud SDK (for deployment)
- Docker (optional, for containerized deployment)

### Local Development

1. **Clone and setup:**
   ```bash
   git clone https://github.com/sphilius/aistudio-showcase.git
   cd aistudio-showcase
   ```

2. **Set up proxy server:**
   ```bash
   cd src/server_proxy/server
   npm install
   export GEMINI_API_KEY="your-api-key-here"
   npm run dev  # Starts on port 3000 with hot reload
   ```

3. **Access applications:**
   - Open `http://localhost:3000` in browser
   - Navigate to any showcase app

### Proxy Server Endpoints

- **HTTP API:** `POST /api-proxy/...` - Forwards to Gemini API
- **WebSocket:** `WS /api-proxy/...` - Streaming responses
- **Static files:** `/` - Serves frontend apps

### Environment Variables

```bash
GEMINI_API_KEY   # API key for Gemini (required for proxy)
API_KEY          # Alternative name for API key
PORT             # Server port (default: 3000)
NODE_ENV         # Environment (development/production)
```

### Deployment to Google Cloud Run

```bash
# Set API key as secret
echo -n "${GEMINI_API_KEY}" | gcloud secrets create gemini_api_key --data-file=-

# Deploy
gcloud run deploy my-ai-app \
  --source=src/server_proxy \
  --update-secrets=GEMINI_API_KEY=gemini_api_key:latest \
  --allow-unauthenticated
```

---

## Recent Changes & Improvements

### Last 10 Commits (Reverse Chronological)
1. **35be443** - Merge pull request #7 (Latest)
2. **e0a7965** - Merge branch 'google-gemini:main'
3. **2b225db** - Allowlist for proxy headers, clean up logging and errors
4. **92dfd9c** - Merge pull request #6
5. **451365f** - Accurate logging
6. **661fd3e** - Configure rate-limiter for reverse-proxy IPs
7. **c57bf73** - Debug issues
8. **03e8561** - Cleanup comments
9. **3919e65** - Remove local build script
10. **9634744** - Merge branch 'google-gemini:main'

**Focus Areas:** Security hardening, logging improvements, rate limiting fixes, WebSocket proxy stabilization

---

## Common Issues & Troubleshooting

### Issue: "GEMINI_API_KEY not set"
**Solution:** Set environment variable before running:
```bash
export GEMINI_API_KEY="your-key-here"
npm run dev
```

### Issue: Rate limit exceeded
**Problem:** Default is 100 requests per 15 minutes
**Solution:** Increase limit in `server.js` line 44, or implement user-based rate limiting

### Issue: WebSocket connection fails
**Problem:** Proxy header mismatch
**Solution:** Ensure `upgrade` header is properly forwarded (already handled in current code)

### Issue: Streaming responses incomplete
**Problem:** Network timeout or header mismatch
**Solution:** Check browser console for errors, verify API key has correct permissions

---

## Contributing

1. Fork the repository
2. Create a feature branch from `main`
3. Make your changes
4. Sign the Google CLA
5. Submit a pull request with clear description
6. Code review required before merge

See CONTRIBUTING.md for full guidelines

---

## License

Apache License 2.0 - See LICENSE file for details

---

## Contact & Resources

- **Original Repository:** https://github.com/google-gemini/aistudio-showcase
- **Gemini API Docs:** https://ai.google.dev/
- **Google Cloud Run:** https://cloud.google.com/run
- **Contributing:** See CONTRIBUTING.md

---

## Summary

The AI Studio Showcase is a **mature, production-ready project** with:
- ✅ Solid infrastructure foundation (proxy server, rate limiting, Docker)
- ✅ 13 working showcase applications
- ✅ Strong security practices
- ⚠️ Documentation needs expansion
- 🎯 Clear path forward for improvements

**Maturity Level:** Mid-stage (MVP complete, needs documentation and testing infrastructure)
