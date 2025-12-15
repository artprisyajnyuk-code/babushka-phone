# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Product Context

Babushka Phone is a browser-based calling service for Russian-speaking emigrants (30-55 years old) who left Russia in 2022-2025. The service enables:
- WebRTC calls to any Russian phone numbers (mobile, landline, 8-800)
- Virtual Russian +7 phone numbers for receiving SMS (2FA codes from banks)
- Call recording with AI transcription

Target users need to call Russian banks (Sberbank, Tinkoff, VTB), government services (Gosuslugi), and elderly relatives who don't use messengers. See `ai_docs/gtm_manifesto.md` for full GTM strategy.

## Tech Stack

This is a Rails 8.1.1 application using:
- **Database:** SQLite3 with Rails 8's solid adapters (solid_cache, solid_queue, solid_cable)
- **Frontend:** Tailwind CSS 4.4, Hotwire (Turbo + Stimulus), Importmap for JavaScript
- **Assets:** Propshaft asset pipeline
- **Deployment:** Kamal with Docker support
- **Testing:** Minitest with Capybara/Selenium for system tests

## Development Commands

### Setup and Running
```bash
bin/setup                    # Initial project setup
bin/dev                      # Start development server (runs both web server and Tailwind watcher via Foreman)
```

### Testing
```bash
bin/rails test                           # Run all tests
bin/rails test:system                    # Run system tests only
bin/rails test <file>                    # Run a single test file
bin/rails test <file>:<line>             # Run a single test method
bin/rails test <file> --name <pattern>   # Run tests matching name pattern
```

### Code Quality
```bash
bin/ci                       # Run full CI suite (setup, linting, security checks, all tests)
bin/rubocop                  # Lint Ruby code (Rails Omakase style)
bin/rubocop -a               # Auto-fix linting issues
bin/brakeman                 # Run security scanner
bin/bundler-audit            # Audit gems for security vulnerabilities
bin/importmap audit          # Audit importmap for vulnerabilities
```

### Assets
```bash
bin/rails tailwindcss:build      # Build Tailwind CSS
bin/rails tailwindcss:watch      # Watch and rebuild Tailwind CSS
```

### Database
```bash
bin/rails db:migrate             # Run migrations
bin/rails db:rollback            # Rollback last migration
bin/rails db:seed                # Seed database
bin/rails db:seed:replant        # Reset and reseed database
```

## Architecture

### Rails 8 Solid Adapters
This application uses Rails 8's new solid adapters for SQLite-based storage:
- **Solid Cache:** Database-backed caching instead of Redis/Memcached
- **Solid Queue:** Background job processing instead of Sidekiq/Resque
- **Solid Cable:** WebSocket connections instead of Redis-backed Action Cable

Production uses separate SQLite databases for each:
- `storage/production.sqlite3` - main database
- `storage/production_cache.sqlite3` - cache
- `storage/production_queue.sqlite3` - background jobs
- `storage/production_cable.sqlite3` - WebSocket connections

### Hotwire Stack
The application uses Hotwire for SPA-like interactions without heavy JavaScript:
- **Turbo Drive:** Accelerates navigation
- **Turbo Frames:** Decomposes pages into independent contexts
- **Turbo Streams:** Delivers page changes over WebSocket
- **Stimulus:** Lightweight JavaScript framework for adding behavior

### Asset Pipeline
- **Propshaft** handles asset serving (simpler than Sprockets)
- **Importmap** manages JavaScript dependencies without bundling
- **Tailwind CSS 4.4** for styling with JIT compilation

## Code Style

This project follows the Rails Omakase RuboCop configuration. Run `bin/rubocop` before committing.

## CI Pipeline

The `bin/ci` script runs the complete CI suite in this order:
1. Project setup
2. Ruby style check (RuboCop)
3. Security audits (bundler-audit, importmap audit, Brakeman)
4. Unit and integration tests
5. System tests
6. Database seed verification

All checks must pass before deploying.
