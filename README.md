# Smart Campus Room Availability Checker

Classroom project for Software Engineering Practice 14. All rooms and bookings are fictional.

## Run locally

Use Node.js 24 and npm.

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. The default current time is 09:00. Select A101, enter a start time and duration, then choose **Check availability**.

## Verify

```sh
npm run verify
```

This runs ESLint, TypeScript checking, Vitest, and the production build. Run `npm test` for Vitest alone.

Baseline source from the React implementation in [Assignment 6](https://github.com/ROCK032/Software-Engineering/tree/ee1d468e872757f4c531c956831d8a86ddd2cc89/Assignment%206/React).
