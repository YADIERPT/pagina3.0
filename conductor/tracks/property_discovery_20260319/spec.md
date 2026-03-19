# Specification: Property Discovery Screen

## Overview
Implement the main property discovery screen for LuxeEstate, allowing users to browse and search for luxury real estate listings.

## User Stories
- As a buyer, I want to see a list of premium properties so I can explore available options.
- As a buyer, I want to see high-quality images and key details (price, location, features) for each property.

## Functional Requirements
- Display a grid or list of property cards.
- Each card must include:
  - High-resolution main image.
  - Property title/name.
  - Price.
  - Location (City, State/Neighborhood).
  - Key specs (Beds, Baths, Sqft).
- Implement basic filtering/sorting (e.g., by price, location).
- Responsive design for mobile and desktop.

## Technical Requirements
- Use Next.js 16 App Router.
- Styled with Tailwind CSS 4.
- Fetch property data (initially from a local mock file or static data).
- Ensure 90% test coverage for new components and logic.
