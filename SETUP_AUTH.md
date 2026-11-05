# Setting Up Authentication for Local Development

The app uses Clerk for authentication. To run the app locally without authentication errors, you have two options:

## Option 1: Get Free Clerk Development Keys (Recommended)

1. Go to [clerk.com](https://clerk.com) and sign up for a free account
2. Create a new application
3. Copy your development keys from the dashboard:
   - `CLERK_SECRET_KEY` (starts with `sk_test_`)
   - `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` (starts with `pk_test_`)
4. Update your `/apps/app/.env.local` file with the real keys

## Option 2: Disable Authentication (Development Only)

To temporarily bypass authentication for local development:

1. Comment out the middleware in `/apps/app/middleware.ts`:

```typescript
// Replace the existing middleware with a no-op
export default function middleware() {
  // No-op middleware for development
}
```

2. Create a mock auth context for development (not recommended for production-like testing)

## Current Status

The app is currently configured with dummy authentication values which cause Clerk to throw validation errors. This is expected behavior - Clerk validates that the keys follow the correct format AND are valid keys from their service.

To proceed with local development, use Option 1 above to get free development keys from Clerk.
