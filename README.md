# NoQis Support Desk: Project Showcase

A one-page visual summary of the NoQis Support Desk, the email-driven ticketing system for NoQis CDN support. Phases 0
to 3 (foundations, the ticket core, email, and SLA timers with on-call paging) are built. Phase 4, the agent console,
is underway: queues, the ticket view, the NoQis look with a light mode, the ticket panels, CDN providers, type and
category, team queues, the update box, watching, @mentions, phone calls, and merge and spam, with a collision warning
in review. The next round is designed: wider-issue trends, internal incidents with mass updates and an RCA, spam
attack handling with sender lists, and an "I think I'm affected" alert in the customer portal.

Open `index.html` in a browser. It shows:

- The agent console: queues, a ticket page with its panels, light mode, and the new-ticket form (`screenshots/`)
- Two approved designs, marked as such: an incident page and the customer portal alert
- What happens when an agent saves a change, and how the audit hash chain links entries
- The rules the system enforces and where each one is tested
- Progress against the project roadmap
- How to run the app and a walkthrough checklist
- The decisions made so far

The application code lives in [noqis-ticketing-system](https://github.com/shensabo1/noqis-ticketing-system), a private
repository, merged through pull requests (59 so far). Last updated December 5, 2026.

All organizations, people, and tickets shown are invented sample data.
