# Sentry Setup Guide

This guide covers the essentials for configuring Sentry for error tracking and user feedback in our Next.js application.

## 1. Account Setup
- Create an account at [sentry.io](https://sentry.io/signup/).
- Create a new project, select **Next.js** as your platform.

## 2. Installation
Run the Sentry Next.js wizard to automatically configure your project:
```bash
npx @sentry/wizard@latest -i nextjs
```

## 3. Configuration
- The wizard will create `sentry.client.config.ts`, `sentry.server.config.ts`, and `sentry.edge.config.ts`.
- It will also update your `next.config.ts` to include the Sentry webpack plugin.

## 4. Environment Variables
Add the following to your `.env.local` (get these from your Sentry project settings):
```env
SENTRY_DSN=your_public_dsn_here
SENTRY_AUTH_TOKEN=your_auth_token_here
```

## 5. Enable User Feedback
To capture user feedback when errors occur, use the Sentry Feedback Widget.
In `sentry.client.config.ts`, ensure the feedback integration is added:
```typescript
import * as Sentry from "@sentry/nextjs";

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  integrations: [
    Sentry.feedbackIntegration({
      colorScheme: "dark", // or "light"
    }),
  ],
});
```

## 6. Verification
- Create a button in your app that throws an error when clicked to verify it appears in your Sentry dashboard.
- Ensure the user feedback widget triggers on error.
