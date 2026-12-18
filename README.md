<p align="center">
  <img src="screenshots/banner.png" alt="NoQis Support Desk: Real engineers. Real answers. Nothing lost along the way." width="100%">
</p>

<p align="center">
  <b>The support desk behind <a href="https://www.noqis.io/index.html">NoQis</a>: human help for the teams who keep websites fast and safe.</b>
</p>

<p align="center">
  <a href="#the-agent-console">Agent console</a> ·
  <a href="#the-customer-portal">Customer portal</a> ·
  <a href="#what-it-does">What it does</a> ·
  <a href="#built-on-trust">Built on trust</a> ·
  <a href="#bring-it-to-your-company">Bring it to your company</a>
</p>

---

When a checkout page goes down, nobody wants to argue with a chatbot. They want a person who knows their setup, answers
quickly, and stays with the problem until it is fixed.

NoQis Support Desk is built around that. Customers just send an email, or open a request from the portal. Behind it,
engineers get one clear place to see what is urgent, who owns it, what has been tried, and whether other customers are
seeing the same thing.

> **A person answers every ticket.** AI never writes or sends a reply to a customer.

The desk is in active development. Screens marked **Design** are approved designs that are still being built. Every
customer, person, and ticket shown is invented. For an interactive tour, open [`index.html`](index.html) in a browser.

## The agent console

### The whole day in one view

<img src="screenshots/ticket-list.png" alt="The ticket queue, with a banner pointing out that several customers report a similar problem" width="100%">

Every open ticket with its owner, priority, and time left to respond. Queues for each team, saved filters, and a count
on everything. When several customers report the same kind of problem, the desk spots the pattern and says so. And
when the day is done, tickets close one at a time or many at once.

### Everything about a ticket, side by side

<img src="screenshots/ticket-page.png" alt="A critical ticket with the conversation, an internal note, response timers, and the reply box" width="100%">

The conversation, the team's private notes, and the clock sit together. Notes look nothing like customer replies, so
they are hard to mix up. One box writes a customer update, an internal note, or a record of a phone call, with files
attached. Every update shows whether the customer's email arrived.

### The customer, without asking twice

<img src="screenshots/customer-panels.png" alt="Five panels beside a ticket: Customer, Setup notes, History, Related tickets, and Origin health" width="100%">

Beside every ticket: who the customer is and what plan they are on, setup notes the whole team shares, their past
tickets, similar tickets from the same company, and a view of how their site is responding from around the world.
Customers do not have to explain their setup twice.

### One problem, many customers, one response

<img src="screenshots/incident.png" alt="An incident showing customers affected and the customer tickets linked to it" width="100%">

Turn a pattern into an incident with one click. Related tickets are linked, unsure matches are flagged for a person to
check, and the impact is counted. One update, written by a person, reaches everyone affected, each on their own private
ticket. Serious incidents reach the on-call engineer and can alert the whole company.

### Replies worth opening

<table>
  <tr>
    <td width="42%"><img src="screenshots/email.png" alt="A branded email reply from a named engineer, with the ticket's status"></td>
    <td width="58%"><img src="screenshots/light-mode.png" alt="The ticket queue in light mode"></td>
  </tr>
  <tr>
    <td>Customers get a clear email from a named engineer, with where their ticket stands, and simply reply to it.</td>
    <td>Dark by default, with a light mode one click away.</td>
  </tr>
</table>

### Keeping the noise out

<img src="screenshots/sender-lists.png" alt="Sender lists with blocked domains and IP ranges, and blocked mail kept for review" width="100%">

Spam waves are gathered up and handled together, not one by one. Team leads block unwanted senders by address, domain,
or network, and blocked mail is kept for review, so nothing a real customer sends is lost.

### Yours to shape

<table>
  <tr>
    <td width="50%"><img src="screenshots/admin-statuses.png" alt="Admin settings for statuses and which status can follow which"></td>
    <td width="50%"><img src="screenshots/audit-log.png" alt="The audit log with filters and export"></td>
  </tr>
  <tr>
    <td>Admins change statuses, categories, response targets, business hours, teams, and email routing on screen, with no new release.</td>
    <td>Every change is in a readable history that can be searched and exported, and that shows if anything was tampered with.</td>
  </tr>
</table>

## The customer portal

*Design: approved and being built.*

<img src="screenshots/portal-home.png" alt="The customer portal: summary boxes, tickets that need a reply, the ticket list, and common requests" width="100%">

Customers sign in from the NoQis website and see every ticket at a glance: what is open, what is waiting on them, and
for how long. Common requests are one click away, and a customer admin sees the whole company's tickets.

<table>
  <tr>
    <td width="50%"><img src="screenshots/portal-new-request.png" alt="The New request form with urgency, affected domain, CDN, and attachments"></td>
    <td width="50%"><img src="screenshots/portal-ticket.png" alt="A customer's ticket with their Edge Ninja, the conversation, and a reply box"></td>
  </tr>
  <tr>
    <td>A short request form that asks for what helps an engineer answer fast.</td>
    <td>Each ticket names the engineer looking after it, shows its history in plain words, and takes a reply.</td>
  </tr>
</table>

<img src="screenshots/portal-alert.png" alt="A pop-up in the portal: We're investigating errors on some sites served by CDN A, with I think I'm affected" width="100%">

During a wider problem, customers who may be affected see it as soon as they sign in. One click opens a ticket for them
and keeps them updated.

## What it does

| | |
| --- | --- |
| 📬 **Email first** | Send an email, get a ticket. Replies land in the right conversation, attachments included. |
| ⏱️ **Clocks you can trust** | Response targets follow each customer's plan and business hours, with warnings before time runs out. |
| 🚨 **Urgent means urgent** | Critical problems reach an on-call person, not just an inbox. |
| 🔎 **Spots wider issues** | Similar reports from different customers are brought together before they become a flood. |
| 🤝 **Made for teams** | Team queues, mentions, watchers, and a heads-up when a teammate is already replying. |
| 🧹 **Keeps noise out** | Spam waves and unwanted senders are handled together, not one by one. |
| 🎛️ **Yours to shape** | Admins change categories, statuses, targets, and teams on screen, with no new release. |
| 🙋 **Customers in the loop** | A portal for following tickets, opening requests, and saying "I think I'm affected". |

## Built on trust

- **Customers stay separate.** Each customer sees only their own organization's tickets, and automated tests check it.
- **Private notes stay private.** Internal notes and incidents are kept out of everything a customer can see.
- **Every change leaves a trace.** Who did what, and when, goes into a history built to reveal tampering.
- **Nothing is lost.** Every email is stored before it is processed, including mail from blocked senders.
- **Files are checked.** Attachments are scanned for viruses before they can be sent.
- **Strong sign-in for staff.** Every agent needs a second step to sign in.
- **Checked on every change.** Automated tests and security scans run on every change.

## Bring it to your company

NoQis Support Desk was built for NoQis, its first edition, and designed so it can be rebranded: your name, logo,
colors, email templates, and terms, on your own separate install.

Interested, or want something built for your own team? [Let me know on LinkedIn](https://www.linkedin.com/in/shen-sabo/).

**Built with** TypeScript, React, Fastify, and PostgreSQL.
