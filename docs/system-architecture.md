# System Architecture

## Overview

The Mingle Get Together 2026 check-in system consists of a web-based check-in interface, automated workflows, a Telegram bot, and a central data store.

The components work together to manage attendee verification, check-ins, team allocation, walk-in registration, and email confirmations.

## System Components

| Component | Responsibility |
|---|---|
| Lovable | Staff access page and check-in interface |
| n8n | Workflow automation and business logic |
| Google Sheets | Central database for attendee and check-in records |
| Telegram Bot | Alternative check-in interface for authorised staff |
| Email Service | Sends attendee confirmation emails |

## Web Check-in Flow

1. Registration staff open the check-in website.
2. Staff enter an access code to gain access.
3. Staff enter the attendee's email address.
4. The system checks Google Sheets for the registration record.
5. The system verifies whether the attendee has already checked in.
6. If the attendee is eligible, the system completes the check-in.
7. The round-robin allocation logic assigns the attendee to one of four teams.
8. The attendee's check-in status, timestamp, and assigned team are stored in Google Sheets.
9. A confirmation email is sent to the attendee.

## Telegram Check-in Flow

The Telegram bot provides an alternative interface for registration staff.

1. Staff interact with the Telegram bot.
2. The bot verifies the staff member's Telegram Chat ID.
3. Staff submit an attendee's email address.
4. The system checks the registration record in Google Sheets.
5. If the attendee is eligible, the system checks them in and assigns a team.
6. The updated information is saved in Google Sheets.
7. A confirmation email is sent.

### Walk-in Registration

For attendees without existing registration records:

1. The bot requests their name and email address.
2. The system creates a new registration record in Google Sheets.
3. The attendee is checked in.
4. A team is assigned automatically.
5. A confirmation email is sent.

## Team Allocation Logic

The system uses a round-robin allocation approach across four teams.

Each successful check-in advances the allocation sequence to the next team.

This helps distribute attendees evenly without requiring manual team assignments.

## Centralised Data Management

Google Sheets serves as the central database.

It stores:
- Attendee names
- Email addresses
- Registration records
- Check-in status
- Check-in timestamps
- Assigned teams
- Team allocation tracking

Both the website and Telegram bot use the automated system to access and update attendee records.

## Architecture Summary

The system connects multiple interfaces and automation workflows to one central data source.

The website and Telegram bot provide staff access, n8n handles the automation and processing, Google Sheets stores the records, and the email service handles attendee confirmations.
