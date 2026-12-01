# Ticket Drop — Week 8 Capstone Submission

**Live website:** https://ticketixnet.netlify.app/  
**GitHub repository:** https://github.com/oyebanjijoseph1-max/Myticketdrop

Ticket Drop is an event-discovery and ticket-claiming prototype designed around the journey **Discover → Explore → Claim → Manage**.

## Included

- `index.html` — standalone interactive demo. Open this file in a modern browser; no install is required.
- `src/main.tsx` and `src/styles.css` — React/TypeScript implementation files included as project source.
- `package.json`, `vite.config.ts`, `tsconfig.json` — development scaffold/configuration for the React/Vite source.
- `Ticket_Drop_Formal_Specification_and_Project_Blueprint.pdf` and `.docx` — formal scope, specification, and blueprint.

## Prototype functionality

- Browse event cards and event details
- Search and category filtering
- Save/favorite events
- Claim demo tickets and view confirmation codes
- View/manage claimed tickets and cancel a claim
- Sold-out/waitlist demonstration states
- Newsletter form demo
- Responsive layouts for desktop and mobile

## Running the demo

**Quick start:** Open `index.html` directly in your browser. The demo uses browser `localStorage` for local persistence.

**Vite scaffold:** The included React/Vite files are supplied as source. Dependencies listed in `package.json` require installation (`npm install`) before running the development server (`npm run dev`). The standalone HTML is the quickest way to demonstrate the current interactive prototype.

## Scope and limitations

This is a frontend prototype, not a production ticketing service. Demo data and claim counts are browser-local and are not shared across users or devices. There is no production authentication, backend database, payment processing, or server-side transactional/concurrency protection against overselling. A production version would require backend services and database transactions, with authentication, authorization, and reliable waitlist allocation.

## Design / product journey

1. **Discover** events from the landing page.
2. **Explore** using search, filters, favorites, and event details.
3. **Claim** a demo ticket and receive a generated confirmation code.
4. **Manage** tickets in the My Tickets view, including cancellation and waitlist demo states.

The prototype is intended for capstone review and demonstration of product thinking, scope decisions, AI-assisted implementation, and review—not production use.
