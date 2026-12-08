# Dadyar administration panel

A Persian-language Next.js interface for platform administrators. It brings lawyer and client accounts, cases, payments, subscription plans, FAQs and support tickets into one workspace. The panel uses the Dadyar backend for authentication and administrative actions.

## Connect to a local API

1. Start the [Dadyar backend](https://github.com/Aihan-2005/dadyarBack) and allow the frontend origin in its CORS configuration.
2. Create `.env.local` in this repository with `NEXT_PUBLIC_API_BASE_URL=http://localhost:5000/api/v1` if the API runs on its default port.
3. Install and launch the frontend:

```sh
npm ci
npm run dev
```

Open `http://localhost:3000/login` with an administrator account. The auth service checks for the `ADMIN` role. The API client keeps the access token in memory and handles session refresh. The base URL is required for API calls.

## Find an admin workflow

| Area | Pages |
| --- | --- |
| Account management | [Lawyers](app/lawyers), [clients](app/clients) and [client–lawyer records](app/client-lawyers) |
| Billing | [Subscription plans](app/subscription-plans), [payments](app/payments) and [sold accounts](app/sold-accounts) |
| Support | [Tickets](app/tickets) and [FAQs](app/faq) |

[Endpoint definitions](lib/api/endpoints.ts) map these workflows to the backend. [Services](services) translate API responses into the shapes used by the screens.
