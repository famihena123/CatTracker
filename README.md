# Cat Tracker - CS 319 Sprint 2

**Author:** Fahamida Hena

## Purpose
Cat Tracker is a web application for managing cat profiles and recording their locations.

## Completed Features
- Add, view, edit, and delete cat profiles.
- Add location records for saved cats (US-05).
- Automatically record dates and times.
- View location history for each cat (US-06).
- Display location history in newest-first order.
- View the last recorded location and timestamp on each cat's profile (US-07).
- Automatically update the last location when a new location is saved.
- Display a message when no location has been recorded.
- Validate user input.
- Save profiles and location records using localStorage.

## Technologies
- HTML5
- CSS3
- JavaScript
- Browser localStorage
- Node.js and npm
- Vitest
- Git and GitHub

## Prerequisites
A modern web browser is required to run the application.
Node.js and npm are required to run automated tests.

## Installation and Running
1. Download or clone the repository.
2. Open the project folder.
3. Open index.html in a web browser.

## Automated Testing
Run the following commands in the project folder:

    npm ci
    npm test

Ten automated tests cover location recording, input validation, storage, location history, and the last recorded location.

- US-05: 4 tests passed.
- US-06: 3 tests passed.
- US-07: 3 tests passed.

All 10 automated tests passed successfully after merging into the main branch.

## Known Limitations
- Live GPS tracking is not implemented.
- Locations must be entered manually.
- Data is stored locally in the browser.
- No user accounts or cloud backups.
- This is a classroom prototype.

## GitHub Repository
https://github.com/famihena123/CatTracker