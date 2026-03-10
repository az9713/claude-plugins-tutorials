# Stripe

## Overview

| Field       | Value           |
|-------------|-----------------|
| Name        | stripe          |
| Version     | 0.1.0           |
| Author      | Stripe          |
| Type        | External Plugin |
| Homepage    | https://docs.stripe.com |
| Repository  | https://github.com/stripe/ai |
| License     | MIT             |

The Stripe plugin gives Claude Code deep knowledge of the Stripe payments platform. It connects to Stripe's official MCP server, providing access to API documentation, error code explanations, test card references, and opinionated best-practice guidance covering the full Stripe integration surface: one-time payments, subscriptions, Connect platforms, webhooks, and more.

Whether you are building a new integration or maintaining an existing one, the plugin helps you write idiomatic, up-to-date Stripe code and avoid common pitfalls with deprecated APIs.

---

## Installation

Run the following command inside Claude Code:

```
claude plugin add stripe
```

---

## Configuration

Stripe uses an HTTP-based MCP server hosted by Stripe. No authentication is required to access the MCP server itself; Stripe API key authentication is handled at the application level in your own code.

**MCP server definition (.mcp.json):**

```json
{
  "mcpServers": {
    "stripe": {
      "type": "http",
      "url": "https://mcp.stripe.com"
    }
  }
}
```

**Transport type:** HTTP (remote server)

**Authentication:** None required for the MCP server. Your own Stripe secret keys (`sk_test_***` / `sk_live_***`) are used only in the application code you write — never transmitted to the MCP server.

---

## Commands

### `/explain-error [error_code]`

**Argument:** An error code (e.g., `card_declined`) or a full error message string.

Provides a comprehensive breakdown of a Stripe error:

- Plain-English explanation of what the error means
- Common root causes
- Specific handling recommendations
- Production-ready error handling code in your project's language, including how to catch the error, display a user-friendly message, and decide whether a retry is appropriate
- Related error codes to be aware of
- Link to the relevant Stripe documentation

**Example usage:**

```
/explain-error insufficient_funds
/explain-error "Your card was declined."
/explain-error card_declined
```

---

### `/test-cards [scenario]`

**Argument (optional):** A testing scenario such as `declined`, `3dsecure`, `fraud`, `insufficient_funds`, `lost_card`.

Displays Stripe test card numbers organized by scenario. When a scenario is provided, only cards relevant to that scenario are shown. Without an argument, shows the most commonly used cards across all categories.

Each card entry includes:
- Card number formatted with spaces
- Expected behavior when charged
- Expiry and CVC notes (any future date, any 3-digit CVC)
- Visual indicators: success, authentication required, or declined

Only works in test mode. Links to https://docs.stripe.com/testing.md for the full reference.

**Example usage:**

```
/test-cards
/test-cards declined
/test-cards 3dsecure
/test-cards fraud
```

---

## Skills

### `stripe-best-practices`

**Trigger:** Active whenever you are working on Stripe-related code.

**Description:** Best practices for building Stripe integrations. Covers the full integration surface and steers Claude toward modern, recommended patterns.

**Key guidance this skill enforces:**

| Topic                   | Recommendation                                                                                       |
|-------------------------|------------------------------------------------------------------------------------------------------|
| Primary payments API    | Prefer `CheckoutSessions` for on-session payments (supports one-time and subscriptions)              |
| Off-session / custom    | `PaymentIntents` is acceptable for off-session or fully custom checkout flows                        |
| Deprecated APIs         | Never use `Charges API` — always migrate to Checkout Sessions or Payment Intents                     |
| Frontend integration    | Prefer Stripe-hosted or embedded Checkout; use `Payment Element` for advanced customization          |
| Legacy elements         | Never recommend the legacy `Card Element` or Payment Element in card-only mode                       |
| Deprecated sources      | Never recommend `Sources API` or `Tokens` for saving payment methods; use `Setup Intent API`         |
| Dynamic payment methods | Turn on dynamic payment methods in the dashboard instead of hardcoding `payment_method_types`        |
| Subscriptions / Billing | Use `Billing APIs` and combine with Stripe Checkout for subscription use cases                       |
| Connect platforms       | Use direct charges or destination charges; refer to controller properties (not Standard/Express/Custom)|
| PCI compliance          | Direct PAN server-side handling requires proven PCI compliance; guide users to migration process     |
| API version             | Always default to the latest API and SDK version unless specified otherwise                          |

**Reference links surfaced by this skill:**
- [Integration Options](https://docs.stripe.com/payments/payment-methods/integration-options.md)
- [API Tour](https://docs.stripe.com/payments-api/tour.md)
- [Go Live Checklist](https://docs.stripe.com/get-started/checklist/go-live.md)
- [Subscription Use Cases](https://docs.stripe.com/billing/subscriptions/use-cases.md)
- [Connect Integration Recommendations](https://docs.stripe.com/connect/integration-recommendations.md)

---

## How to Use

After installing, interact naturally in Claude Code. The MCP server, commands, and skill all work together:

- Ask Claude to implement a payment flow and the `stripe-best-practices` skill ensures modern patterns are used.
- Paste a Stripe error from your logs and use `/explain-error` to get a full analysis.
- Before running tests, use `/test-cards` to get the right card numbers for the scenario you are testing.

**Example natural language prompts:**

- "Add a Stripe Checkout session to my Express.js checkout endpoint."
- "Set up a subscription billing flow using Stripe Billing and Checkout."
- "How do I handle webhook signature verification in Python?"
- "Migrate my existing Charges API usage to PaymentIntents."

---

## Use Case Examples

### 1. Building a new checkout integration

You are adding payments to a SaaS app for the first time:

> "Create a checkout endpoint that uses Stripe CheckoutSessions to handle one-time payments with dynamic payment methods enabled."

The `stripe-best-practices` skill guides Claude to use `CheckoutSessions` with dynamic payment methods rather than a deprecated `Charges` call, producing code that follows current Stripe recommendations out of the box.

### 2. Debugging a declined payment in production

Your logs show `card_declined` errors and you need to understand what is happening:

```
/explain-error card_declined
```

Claude returns a detailed breakdown: common decline reasons (fraud rules, issuer block, insufficient funds), how to differentiate them using the `decline_code` field, user-facing message recommendations, and whether retrying with the same card is likely to succeed.

### 3. Testing a 3D Secure authentication flow

You have implemented 3D Secure handling and want to verify all paths work:

```
/test-cards 3dsecure
```

Claude lists all Stripe test cards that trigger 3D Secure, including cards that require authentication, cards where authentication is attempted but not required, and cards where authentication fails — each with the exact card number and expected behavior.

---

## Requirements

| Requirement         | Detail                                                  |
|---------------------|---------------------------------------------------------|
| Claude Code version | Latest recommended                                      |
| Network             | Outbound HTTPS access to `mcp.stripe.com`               |
| Stripe account      | Required for your own API keys (not for the MCP server) |
| API keys            | Use `sk_test_...` keys during development               |

**Stripe documentation:** https://docs.stripe.com
**Plugin repository:** https://github.com/stripe/ai
