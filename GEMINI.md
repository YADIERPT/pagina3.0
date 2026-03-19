# Project Context: LuxeEstate

## Overview
LuxeEstate is a premium real estate application. This workspace contains a Next.js implementation and a set of design resources/prototypes used as a reference for building the application.

## Directory Structure
- `test/`: The main Next.js application codebase.
- `prd/resources/luxu-real-state/`: Design resources, including HTML/CSS prototypes and screen captures for various application screens (e.g., home discover, property details, search filters).
- `.agents/skills/`: Custom agent skills for architectural solutions, documentation engineering, and prompt enhancement.

## Tech Stack (Next.js Project)
- **Framework:** Next.js 15/16 (App Router)
- **Library:** React 19
- **Styling:** Tailwind CSS 4
- **Language:** TypeScript
- **Fonts:** Geist (Sans and Mono)

## Building and Running
Commands should be executed within the `test/` directory.

- `npm run dev`: Starts the development server at `http://localhost:3000`.
- `npm run build`: Compiles the application for production.
- `npm run start`: Starts the production server.
- `npm run lint`: Runs ESLint to check for code quality issues.

## Development Conventions
- **App Router:** Follow Next.js App Router conventions (routes defined in `app/`).
- **Styling:** Use Tailwind CSS 4 utility classes. Prefer the new `@theme` block in `globals.css` for customizations.
- **Components:** Organize components within the `app/` directory or a dedicated `components/` directory (if created).
- **Design Alignment:** Refer to the prototypes in `prd/resources/luxu-real-state/` for UI/UX implementation details, including colors, typography, and layout.

## Design Reference
The `prd/resources/luxu-real-state/` directory contains:
- `add_edit_property_form/`: UI for property management.
- `admin_user_directory_cards/`: UI for user administration.
- `favorites_list_screen/`: UI for saved properties.
- `home_discover_screen/`: The main landing/discovery page.
- `property_details_screen/`: Detailed view for individual properties.
- `property_management_dashboard/`: Admin dashboard for property owners.
- `schedule_visit_screen/`: Booking/scheduling interface.
- `search_filters_screen/`: Advanced search and filtering.
- `social_login_and_registration/`: Authentication flows.
- `user_profile_screen/`: User account management.
