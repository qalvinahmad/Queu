<p align="center"><img src="assets/icon.png" width="112" alt="Queu"></p>

# Queu

A queue number system for clinics and service counters. Visitors take a number, staff call it from the counter, and a TV display announces it. It runs entirely in the browser, with no server or account.

<p align="center"><img src="promo.gif" width="640" alt="A visitor takes a number while staff call it"></p>

| Take a number | Ticket with QR | Counter |
| --- | --- | --- |
| ![Registration](assets/previews/preview-1.png) | ![Ticket](assets/previews/preview-2.png) | ![Counter](assets/previews/preview-3.png) |

| TV display | Dashboard | Scanned ticket |
| --- | --- | --- |
| ![TV display](assets/previews/preview-4.png) | ![Admin dashboard](assets/previews/preview-5.png) | ![Page opened by the ticket QR code](assets/previews/preview-6.png) |

**[Live demo](https://queuapp.vercel.app/)**

## Features

- Visitors take a number without signing in; staff screens are protected by a PIN
- The ticket QR code opens a page showing only the number and service, never a name or phone number
- Counter and TV screens stay in sync between tabs of the same browser
- Counter screen: call next, recall, complete or skip, with voice announcement
- TV display with the number being called and the waiting list; background music is turned down during voice calls
- Admin dashboard, today's statistics, and management of services and counters

## Built with

Flutter (web). Data is stored on the device, in the browser's local storage, so separate devices do not share a queue.

Screens show sample data from a local test run. The source code is private.

[Watch the video](assets/promo.mp4)

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The code lives in a private repository. Access can be provided on request for hiring or review purposes.

<img src="assets/source/private-repo.png" width="720" alt="Private repository on GitHub">
