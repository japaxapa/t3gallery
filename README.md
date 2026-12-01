# T3 Gallery

> **Project status: tutorial-based full-stack image gallery.**  
> This repository is based on Theo's T3 App Router Tutorial and contains a working implementation of several full-stack gallery features. It is an educational project rather than a production-hardened image hosting service.

## Overview

T3 Gallery is a web application where authenticated users can upload images and browse their personal image collection. The gallery stores image metadata in a PostgreSQL database, uses Clerk for authentication, and delegates image file storage and upload handling to UploadThing.

Users who are signed in can view their uploaded images, open an individual image page, see uploader and upload-date information, and delete images. The application also includes product analytics through PostHog and error monitoring integration through Sentry.

## Technology stack

- **Next.js 15** — App Router and server-rendered pages
- **React 18**
- **TypeScript 5**
- **Tailwind CSS 3** — styling
- **Clerk** — authentication and user identity
- **PostgreSQL** — relational database
- **Neon serverless driver** — PostgreSQL connectivity
- **Drizzle ORM / Drizzle Kit** — schema definition and database queries/migrations
- **UploadThing** — image upload service
- **Sentry** — error monitoring integration
- **PostHog** — product analytics
- **Zod / T3 Env** — environment variable validation
- **Sonner and Radix UI** — toast notifications and UI primitives
- **pnpm** — package management

## Features implemented

### Authentication and access control

- Clerk is integrated through the application provider and middleware.
- Signed-in and signed-out states control the gallery and navigation UI.
- Authenticated users can access their own gallery.
- Server-side image queries check the current Clerk user.
- Individual image retrieval verifies that the image belongs to the requesting user.
- Upload middleware rejects unauthenticated upload requests.

### Image upload and storage

- UploadThing is configured with an image upload route.
- Uploads are limited to 4 MB per image and up to 40 files per upload request.
- The server associates upload metadata with the authenticated Clerk user.
- On upload completion, image name, URL, and owner ID are stored in PostgreSQL.

### Gallery and image details

- The home page retrieves the current user's images from the database.
- Images are displayed in a gallery grid with links to individual image pages.
- Individual image routes use a dynamic `[id]` segment.
- The image detail view displays the image, its name, uploader information, and creation date.
- Users can delete an image through a Server Action.
- Deletion is scoped to both the image ID and the authenticated user's ID.

### Analytics and monitoring

- PostHog is initialized on the client and identifies signed-in users.
- Server-side analytics records image deletion events.
- Sentry is integrated through the Next.js configuration.
- PostHog requests are routed through Next.js rewrites.

### Database

The Drizzle schema defines an `images` table containing:

- `id` — generated integer primary key
- `name` — uploaded file name
- `url` — uploaded image URL
- `userId` — owning Clerk user ID
- `createdAt` and `updatedAt` — timestamps

The database connection uses the Neon serverless PostgreSQL driver.

## Architecture and implementation notes

- Uses the Next.js App Router with a root layout and server-rendered pages.
- Separates database access and user-scoped queries into server-only modules.
- Uses Drizzle ORM for typed database operations.
- Uses Clerk middleware and server-side auth checks to enforce access.
- Uses a dedicated UploadThing route handler and file router.
- Uses Server Actions for image deletion.
- Uses a client-side PostHog provider for analytics identity and events.
- Uses environment variable validation through T3 Env and Zod.

## Current limitations and items to verify

The following points are based on the inspected repository and should be considered before presenting this as production-ready:

- Rate limiting with Upstash is listed as a TODO in the original project checklist and was not found in the inspected implementation.
- No automated test suite or test command was identified in the package scripts.
- The Next.js configuration sets `typescript.ignoreBuildErrors` and `eslint.ignoreDuringBuilds` to `true`, so a successful production build does not by itself confirm that type checking and linting pass.
- The deletion query is scoped to the authenticated user's image, but the inspected implementation does not show deletion of the corresponding remote file from UploadThing storage.
- The image detail component uses a standard `img` element, while the project checklist marks Next/Image as completed; this may indicate that the detail view still needs to be updated.
- The delete action calls `revalidatePath("/ ")`; verify the path because it contains a trailing space.
- The gallery layout and image selection, infinite scrolling, and folders/albums are listed as possible future challenges rather than implemented features.

## Getting started

### Prerequisites

- Node.js
- pnpm (the repository specifies pnpm 9.14.4)
- A PostgreSQL database compatible with Neon
- Clerk, UploadThing, Sentry, and PostHog accounts/configuration for the corresponding integrations

### Install dependencies

```bash
pnpm install
```

### Configure environment variables

Create a local environment file based on `.env.example` and provide the required database, Clerk, UploadThing, Sentry, and PostHog configuration values. Do not commit secrets.

### Run the development server

```bash
pnpm dev
```

## Available scripts

| Command | Description |
| --- | --- |
| `pnpm dev` | Starts the Next.js development server. |
| `pnpm build` | Builds the Next.js application. |
| `pnpm start` | Starts the production server. |
| `pnpm typecheck` | Runs TypeScript without emitting files. |
| `pnpm lint` | Runs the configured Next.js lint command. |
| `pnpm check` | Runs linting and TypeScript checks. |
| `pnpm format:write` | Formats supported source files with Prettier. |
| `pnpm format:check` | Checks formatting with Prettier. |
| `pnpm db:generate` | Generates Drizzle migrations. |
| `pnpm db:migrate` | Applies Drizzle migrations. |
| `pnpm db:push` | Pushes the Drizzle schema to the database. |
| `pnpm db:studio` | Opens Drizzle Studio. |

## Repository structure

- `src/app/` — App Router pages, layouts, API routes, and UI components.
- `src/app/api/uploadthing/` — UploadThing file router and route handler.
- `src/app/_components/` — shared navigation and upload UI.
- `src/app/_analytics/` — PostHog client provider.
- `src/server/db/` — Drizzle database connection and schema.
- `src/server/queries.ts` — authenticated image queries and deletion logic.
- `src/common/` — shared image detail view.
- `src/middleware.ts` — Clerk middleware.
- `src/env.js` — environment variable validation.
- `drizzle.config.ts` — Drizzle Kit configuration.
- `next.config.js` — Next.js, PostHog rewrites, and Sentry configuration.

## Learning outcomes demonstrated

- Building a full-stack application with Next.js App Router.
- Integrating third-party authentication.
- Enforcing user-level authorization in server-side database queries.
- Uploading files through a managed upload service.
- Persisting file metadata in PostgreSQL with Drizzle ORM.
- Implementing Server Actions for data mutations.
- Validating environment variables with Zod and T3 Env.
- Integrating analytics and error monitoring.
- Managing database schema and migrations with Drizzle Kit.

## Attribution and learning context

The original repository checklist identifies this project as based on [Theo's T3 App Router Tutorial](https://github.com/t3dotgg/t3gallery). The current repository includes implementation work across authentication, database integration, uploads, analytics, monitoring, and image deletion. Describe it as a tutorial-based project unless additional independent work is confirmed.
