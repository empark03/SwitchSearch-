# SwitchSearch ⌨️

**A React web application for discovering and exploring mechanical keyboard switches.**

## Overview

SwitchSearch helps keyboard enthusiasts browse different mechanical keyboard switches, explore their specifications, watch sound-test videos, and save their favorites. 

## Technologies

- **React** and **JavaScript** — Component-based interface and application state
- **React Router** — Navigation between pages and individual switch details
- **React-Bootstrap / Bootstrap** — Responsive layouts and UI components
- **Vite** — Development and build tooling
- **Web Storage APIs** — Browser-based demo accounts, favorites, and reviews

## Features

- **Switch catalog:** Browse a collection of mechanical keyboard switches with images and specifications.
- **Search and filtering:** Search switches by name and filter by switch type, including linear, tactile, clicky, silent, and Hall effect options.
- **Switch details:** View switch descriptions, actuation force, category, and embedded YouTube sound tests where available.
- **Favorites:** Sign in with a demo account to save switches to a personalized favorites page.
- **Ratings and reviews:** Submit star ratings and written reviews, and remove your own reviews.
- **Responsive interface:** Explore the catalog on different screen sizes using React-Bootstrap components.

## Implementation Highlights

- Organized the interface into reusable components for navigation, search, filtering, and switch cards.
- Used React state and client-side routing to manage browsing, favorites, and switch-detail views.
- Implemented browser-based persistence for demo account information, favorites, and reviews.
- Built interactive forms and conditional UI for signed-in and signed-out users.


## Project Notes

This is a **client-side educational prototype**, not a production authentication system. Demo account credentials are stored in browser storage, so **do not use a real or reused password**. Favorites and reviews are also saved locally in the browser rather than on a backend server.

