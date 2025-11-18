# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. Its core purpose is to provide businesses with an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. The platform features real-time metrics, WhatsApp Business integration, a Notion-style workspace, biometric authentication, Google Calendar synchronization, banking integration, and PWA support with push notifications, all built on a multi-tenant architecture.

## User Preferences
- All configurations should be done through the web interface at `/configuracoes`
- Execute `npm run backup:config` ANTES de exportar para GitHub
- Execute `npm run restore:config` DEPOIS de importar do GitHub
- No changes to integration configurations or data preservation systems

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend.

**Frontend:**
-   **Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern and responsive user interface.
-   **State Management & Routing:** React Query (TanStack) for data fetching and caching, React Router DOM for main routing, Wouter for sub-application routing.
-   **UI/UX:** Professional appearance, biometric support, clean layout, PWA support, and push notifications. Automatically detects mobile vs desktop for appropriate UI rendering.

**Routing Architecture:**
A dual-router system is used:
1.  **Main Router (React Router DOM):** Handles primary routes at `/` level.
2.  **Sub-Router (Wouter):** Handles routes within the Formulários Platform, with a base path of `/formulario`.

**Backend:**
-   **Framework:** Express.js with TypeScript.
-   **Database:** PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based authentication.
-   **Architecture:** Multi-tenant design.
-   **Core Features:** Robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
-   **Integrated Server:** Uses Vite middleware in development mode to serve both frontend and backend from a single port.

**Forms/Formulários System:**
-   **Implementation:** Handled by `server/routes/formularios-complete.ts`, integrating with Supabase for forms and submissions.
-   **Supabase Integration:** Credentials stored in PostgreSQL `supabase_config` table. Supabase tables used include `forms`, `form_submissions`, `workspace_pages`, `workspace_databases`, and `workspace_boards`. Data flow prioritizes Supabase, falling back to local PostgreSQL if not configured. Configuration is available at `/configuracoes`.

**Deployment & Development:**
-   **Replit Environment:** Node.js 20, utilizing Replit's built-in PostgreSQL.
-   **Workflow:** `npm run dev` for development, `npm run build` for production build, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
-   **Deployment:** Configured for autoscale deployment target with build step.

## External Dependencies
The project integrates with several third-party services and APIs, many of which are optional and configurable:

-   **Redis:** Recommended for performance, provides intelligent caching. Falls back to in-memory cache if not configured.
-   **Supabase (OPTIONAL):** For synchronizing and storing form data, workspace pages, and boards.
-   **Evolution API (OPTIONAL):** For WhatsApp Business integration.
-   **Google Calendar API (OPTIONAL):** For synchronizing calendar events.
-   **Pluggy Banking (OPTIONAL):** Integrates with over 200 Brazilian banks.
-   **Sentry (OPTIONAL):** For error monitoring.
-   **Resend (OPTIONAL):** For email delivery.
-   **JWT_SECRET (REQUIRED):** Essential for authentication, configured as a Replit Secret.
-   **SESSION_SECRET & DATABASE_URL:** Auto-configured by Replit.