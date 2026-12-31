Browser Job Agent – Project Plan (SDLC)

Phase 1: SRS Documentation
- Create improved SRS.md under docs/
- Commit SRS.md (already done)

Phase 2: Backend Scaffolding
- FastAPI app (app.py)
- SQLAlchemy models (models.py)
- Routers: health, search, match, resume
- Schemas and database helper
- Commit all backend files (in progress)

Phase 3: Frontend Scaffolding
- React + Tailwind entry point
- HTML, main.jsx, App.jsx, Navbar, JobCardGrid, HeroSection, SettingsPane
- Tailwind config, Vite config, .gitignore
- Commit all frontend files (completed)

Phase 4: Playwright Job Scraper
- src/scraper.py for LinkedIn/Indeed
- Wire scraper into /api/search endpoint
- Commit scraper and update search router

Phase 5: Offline GGUF Model Integration
- Integrate llama-cpp-python into /api/match router
- Model loading and similarity scoring
- Add model binary or download script

Phase 6: CI / GitHub Actions
- .github/workflows/ci.yml
- Jobs: lint (ruff/black), type check (mypy), test (pytest), health check
- On push to main

Phase 7: Unit Tests & Polish
- Add tests/ directory for models, routers, scraper (mocked)
- Refine documentation, README updates
- Final review and release prep

Milestones
- M1: Documentation complete (SRS.md, progress tracking)
- M2: Backend MVP functional (search, health, match stubs)
- M3: Frontend UI usable (search input, job cards)
- M4: Scraper delivering real job listings
- M5: Model‑driven match scores operational
- M6: CI pipeline green on every push
- M7: Release v0.1.0 with core features

Owner: koushikkookatla
Target completion: Q1 2027
