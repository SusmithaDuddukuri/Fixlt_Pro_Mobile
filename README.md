# FixIt Pro (Single Page App – Reliable Version)

This version is a **single HTML file app**. Sign-in and all pages work without redirect loops.

## How to open
1. Extract the zip
2. Open **index.html** (double-click)
3. Sign in with a demo account

## Demo logins
| Role | Username | Password |
|------|----------|----------|
| Admin | admin | admin123 |
| Technician | tech | tech123 |
| Receptionist | desk | desk123 |

## Features
- Sign in / Sign out (same page – works with local files)
- Role-based menu (Admin sees all; others limited)
- Dashboard, Repairs, Customers, Technicians, Parts, Invoices, Settings
- Search, filters, create job, add customer, mark paid / ready
- Dark / Light theme

## Why this version
Previous multi-page versions blinked or failed login because browsers isolate storage between separate HTML files when opened as local files (`file://`). This SPA keeps everything in one page so login and navigation stay stable.
