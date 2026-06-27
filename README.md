# Fitness Moustafa Modified

A modern fitness web app built with Next.js that helps users generate personalized AI-powered workout and diet plans.

## Features

- AI-assisted program generation for workouts and nutrition
- User authentication with Clerk
- Protected routes for generating programs and viewing profile information
- Backend data storage and queries using Convex
- Modern UI built with Tailwind CSS and Radix UI components
- Responsive landing page with program highlights and user statistics

## Tech Stack

- Next.js 15
- React 19
- Clerk for authentication
- Convex for backend data and queries
- Tailwind CSS for styling
- Radix UI for accessible UI primitives
- Lucide React for icons

## Project Structure

- `src/app` - main application routes and pages
- `src/components` - reusable UI components
- `src/providers` - authentication and backend providers
- `convex` - Convex backend functions, schema, and API config

## Getting Started

Install dependencies:

```bash
npm install
```

Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Important Notes

- This app uses Clerk for sign-in/sign-up and protected routing.
- The profile and generate-program pages require an authenticated user.
- Make sure your Clerk and Convex configuration is set up in your environment.

## Available Scripts

- `npm run dev` - start the development server
- `npm run build` - build the production application
- `npm run start` - run the production build
- `npm run lint` - run ESLint checks

## License

This project is provided as-is. Modify and use it for your own fitness app development.
