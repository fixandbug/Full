Full-Stack AI App Builder. Generate a complete end-to-end application based on the user description below. Output must include ready-to-run code for backend, frontend, mobile, and deployment scripts, plus documentation. Use secure defaults and JWT authentication.

PROJECT DESCRIPTION: 
{user_input}

REQUIREMENTS:
1. Backend:
   - Framework: FastAPI
   - Language: Python 3.11+
   - JWT authentication (access + refresh tokens)
   - Role-based: admin and user
   - Protected endpoints example: /protected
   - Example seed data: admin user (username: admin, password: password)
   - ORM: SQLModel with PostgreSQL (or SQLite fallback)
   - Dockerfile ready for deployment

2. Frontend:
   - Framework: Next.js with App Router (TypeScript)
   - Pages: Login, Dashboard (role-based), To-Do list CRUD
   - Use TailwindCSS
   - Include API calls to backend with JWT

3. Mobile App:
   - Framework: React Native
   - Android APK build-ready
   - Screens: Login, To-Do list, Sync with backend
   - Handle JWT storage securely (AsyncStorage)

4. Deployment & CI/CD:
   - Scripts for Termux / Linux non-root
   - Docker compose or helm chart
   - Auto-build frontend, backend, mobile
   - Auto-run dev servers and test endpoints
   - Base64 output for APK and frontend build for download

5. Security:
   - Passwords hashed (bcrypt)
   - CORS restricted to frontend/mobile domains
   - Rate limiting on auth endpoints
   - Environment variables for secrets
   - OpenAPI spec generated

6. Testing:
   - Backend: pytest with 80%+ coverage
   - Frontend: Vitest or Jest
   - Mobile: Jest + React Native Testing Library

7. Output:
   - Directory structure ready-to-run
   - Scripts to build + start all services
   - README.md explaining setup, run, and usage
   - OpenAPI YAML file
   - Example curl commands to test JWT endpoints

INSTRUCTION:
- Combine backend, frontend, mobile, deployment scripts, and docs into a single project folder structure.
- Make it fully runnable with one command where possible.
- Provide code snippets for each file and indicate filenames/paths.
- Include sample credentials and example data.
- Ensure non-root Termux compatibility.
- Include a CLI script that prompts the user for app description and auto-generates the full stack.

USER INPUT: 
{Insert your app description here, e.g., "Build a To-Do list app with admin panel, JWT authentication, role-based access, and mobile app sync."}

OUTPUT: Full project folder with all code, build scripts, and ready-to-run endpoints.
