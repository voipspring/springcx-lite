# SpringCX Lite

A small CRM that runs on the same Asterisk / Issabel server as the PBX. When a call rings an agent's extension, a pop-up in the agent's browser shows who is calling, so they can save the contact and open a ticket without leaving the call.

> SpringCX Lite is a proprietary product. This page describes it; the source code is not published.

## Who it is for

Offices that run their own PBX and want caller information and ticketing on the local network. It has been deployed for a 10-agent, LAN-only customer.

## Features

- Incoming-call pop-up with the caller's contact and open tickets
- Contacts with duplicate-number protection
- Tickets with status, priority, category, assignee, notes and history
- Automatic ticket for a missed call
- Click-to-call
- Call log linked to contacts and tickets (inbound calls)
- Dashboard, team management and CSV export
- Single sign-on with Issabel
- Daily database backups, light and dark mode

## How it works

```mermaid
flowchart LR
  C[Caller] --> P[Asterisk / Issabel PBX]
  P --> S[Agent softphone]
  P -- call events --> L[SpringCX Lite]
  L -- live updates --> B[Agent browser]
```

It listens to call events through the Asterisk Manager Interface, so no dialplan changes are needed.

## Built with

Python, SQLite, Asterisk Manager Interface and Server-Sent Events. Designed for Asterisk 18 on Issabel 5.

## Demo

Available on request: olusola@dayspring.ng
