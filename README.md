# CarRental

React-based Car Rental demo application.

## Overview

Simple car rental UI showcasing listings, search, booking and auth flows.
This workspace received a UI/UX polish: a modern Teal/Indigo/Coral palette, refined buttons/cards, and subtle animations.

## Prerequisites

- Node.js (14+)
- npm (or yarn)

## Install

```bash
npm install
```

## Run (development)

```bash
npm start
```

## Build

```bash
npm run build
```

## Styling notes

- Global variables and motion utilities are in [src/index.css](src/index.css).
- Key component style updates: [src/App.css](src/App.css), [src/components/layout/Header.css](src/components/layout/Header.css), [src/components/layout/Footer.css](src/components/layout/Footer.css).
- Car components: [src/components/cars/CarList.css](src/components/cars/CarList.css), [src/components/cars/CarItem.css](src/components/cars/CarItem.css), [src/components/cars/SearchCar.css](src/components/cars/SearchCar.css).
- Forms and pages: [src/components/booking/BookingForm.css](src/components/booking/BookingForm.css), [src/components/auth/Auth.css](src/components/auth/Auth.css), [src/components/pages/Home.css](src/components/pages/Home.css), [src/components/pages/About.css](src/components/pages/About.css).

If you want richer motion or animated page transitions, I can add `framer-motion` and implement entrance/exit animations.

## Contribution

Feel free to open issues or PRs. For quick visual testing run `npm start` and inspect the UI in the browser.

## License

MIT
