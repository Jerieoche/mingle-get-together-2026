# Mingle Get Together 2026 – Event Check-in Automation System

An automated event check-in and team allocation system built to simplify attendee registration, check-in, team assignment, and confirmation for Mingle Get Together 2026.

## Overview

Every year, Mingle Get Together requires a team to manually manage attendee check-ins and assign people to different teams.

For the 2026 edition, I built an automated system to replace the manual process with a connected solution using Lovable, n8n, Google Sheets, and Telegram.

The system allows authorised registration staff to check in attendees through a web interface or Telegram bot, automatically assign teams, and send confirmation emails.

## Key Features

### 1. Staff Check-in Website
- Built with Lovable.
- Protected by a staff access code.
- Verifies attendee registration using their email address.
- Checks for duplicate check-ins.
- Automatically checks in registered attendees.
- Displays registration and check-in statistics.

### 2. Automated Team Allocation
- Implemented using n8n and Google Sheets.
- Uses a round-robin allocation algorithm.
- Automatically distributes attendees across four teams.
- Maintains a fixed team assignment sequence.

### 3. Telegram Staff Bot
- Provides the same check-in functionality as the website.
- Restricted to authorised staff through Telegram Chat ID verification.
- Supports registered attendees and walk-in registration.
- Automatically registers, checks in, and assigns teams to walk-in attendees.

### 4. Automated Email Confirmation
- Sends confirmation emails after successful check-in.
- Includes the attendee's assigned team.

### 5. Centralised Data Management
Google Sheets serves as the central database for the system.

It stores:
- Attendee names and email addresses.
- Registration records.
- Check-in status.
- Check-in timestamps.
- Assigned teams.
- Team allocation tracking.

## Technology Stack

| Technology | Purpose |
|---|---|
| Lovable | Frontend and staff check-in interface |
| n8n | Workflow automation and system logic |
| Google Sheets | Central database and record management |
| Telegram Bot API | Staff check-in interface |
| Email integration | Automated confirmation emails |

## How It Works

1. Attendees register through the event registration form.
2. Their registration records are stored in Google Sheets.
3. Authorised staff access the check-in website or Telegram bot.
4. The system verifies the attendee's email against existing records.
5. Duplicate check-ins are detected.
6. Successful check-ins trigger automatic team allocation using round-robin logic.
7. The attendee's check-in status, timestamp, and assigned team are saved in Google Sheets.
8. A confirmation email is sent to the attendee.

For walk-in attendees, the system collects their names and email addresses, creates their registration records, and completes the check-in process automatically.

## Project Highlights

- Replaced manual attendee check-in with an automated process.
- Eliminated manual team assignment.
- Introduced duplicate check-in prevention.
- Supported walk-in registration.
- Provided multiple check-in interfaces for registration staff.
- Centralised event records and check-in information.
- Automated attendee confirmation emails.

## Project Status

Built for Mingle Get Together 2026.

## Author

**Jeremiah Oche**

AI Automation Specialist | Workflow Automation | Web3

[LinkedIn](https://linkedin.com/in/jeremiah-oche) · [GitHub](https://github.com/)
