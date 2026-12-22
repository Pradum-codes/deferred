<img src="./public/deferred.svg" alt="Deferred logo" width="96">

# Deferred

![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Stack](https://img.shields.io/badge/Stack-MERN-4F46E5)

**Write now. Deliver later.**

Deferred is an email scheduling and delivery application built using the MERN stack. It aims to simplify delayed email delivery by allowing users to compose, schedule, manage, and track emails through a centralized interface.

## Project Status
Deferred is currently under active development. Features, architecture, and implementation details are subject to change.

## Problem Statement

Sending emails at the right time often requires manual intervention. Users may need to send reminders, follow-ups, or announcements at specific times without being available to send them manually.

Deferred aims to solve this problem by providing a persistent email scheduling system that automatically processes and delivers emails at their scheduled time.

## Planned Features

- Compose and schedule emails.
- Automatic email delivery at scheduled times.
- View and manage scheduled emails.
- Edit or cancel pending emails.
- Track email delivery status.
- View email delivery history.
- Handle and report delivery failures.
- Persistent scheduling across server restarts.

## Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend interface |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| Mongoose | Database modeling |
| Nodemailer | Email delivery |
| Background Worker | Scheduled task processing |

## Proposed Architecture

Deferred follows a client-server architecture with a dedicated background worker responsible for processing scheduled emails.

- **Frontend:** Provides the interface for composing, scheduling, and managing emails.
- **Backend:** Handles API requests, validation, and application logic.
- **Database:** Stores email content, scheduling information, and delivery status.
- **Background Worker:** Identifies pending emails that are due for delivery and processes them.
- **SMTP:** Handles outgoing email transmission.

## Getting Started

Installation instructions, environment variables, and configuration details will be added as development progresses.
---

*Deferred — Write now. Deliver later.*