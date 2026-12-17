# Transcript Request and Tracking

SWE2106 E-tivity 5 · Group A · Mbarara University of Science and Technology

Students submit transcript requests and track them by reference. Registrar staff work through a review queue, record decisions and update each request. Both the browser and Postman connect to the same Express API and SQLite database.

[Submission files and group roster](Submission.md) · [Architecture and page design](design/Design.md) · [Interface mockups](design/Mockups.html)

## Group A members

| Group member |
| --- |
| Byamugisha Alban |
| Akisimire Timothy |
| Odongo Emmanuel Bilal |
| Mumbere Edwin |
| Tibamanya Davis |
| Asuma Kadde Kevin |
| Ocero Brian |
| Nsubuga Francis |
| Arusio Simon Peter |

## Tech stack

<table>
  <tr>
    <td align="center"><img src="docs/icons/nodedotjs.svg" width="36" height="36" alt=""><br>Node.js</td>
    <td align="center"><img src="docs/icons/express.svg" width="36" height="36" alt=""><br>Express</td>
    <td align="center"><img src="docs/icons/sqlite.svg" width="36" height="36" alt=""><br>SQLite</td>
    <td align="center"><img src="docs/icons/javascript.svg" width="36" height="36" alt=""><br>JavaScript</td>
    <td align="center"><img src="docs/icons/html5.svg" width="36" height="36" alt=""><br>HTML</td>
    <td align="center"><img src="docs/icons/css.svg" width="36" height="36" alt=""><br>CSS</td>
    <td align="center"><img src="docs/icons/postman.svg" width="36" height="36" alt=""><br>Postman</td>
  </tr>
</table>

## Local setup

Use Node.js 22.13 or later. In this directory run:

```bash
npm ci
npm run seed
npm start
```

Open http://127.0.0.1:3002. `npm run seed` adds fictional accounts without clearing existing requests. The database is created at `data/registrar.sqlite`. Keep that file between restarts to retain requests. Use `DB_FILE` to choose a different database file and `PORT` to change the port. Node 22 may emit an experimental SQLite warning.

Open `data/registrar.sqlite` in a SQLite viewer to see the tables. SQLite manages the `-wal` and `-shm` companion files while the database is open. The WAL stores changes before SQLite copies them into the main file. The SHM file helps SQLite coordinate access. The table definitions are in `db.js`.

| Role | Email | Demonstration password |
| --- | --- | --- |
| Student | alex.kato@std.must.ac.ug | TranscriptDemo!26 |
| Second student | mary.auma@std.must.ac.ug | TranscriptDemo!26 |
| Registrar staff | registrar@must.ac.ug | TranscriptDemo!26 |

These are local demo sign-ins. Run `npm run seed` after updating an existing copy to switch the original demo accounts to the new addresses and keep their request history.

## App screens

| Screen | How to open it |
| --- | --- |
| Sign in | Open http://127.0.0.1:3002 or click **Sign out** from a dashboard. |
| Create account | Click **Create account** on the sign-in screen. Enter a name, an `@std.must.ac.ug` email and a password. |
| Student dashboard | Use **New request** and **My requests** to submit and track requests. **Registrar notifications** shows recent status changes and any review notes. |
| Registrar dashboard | Sign in with the registrar demo account. Open a request from the **Review queue** to see its history and available status updates. |

Both dashboards show a **Request details** panel when you select a request. New student accounts are saved in SQLite and can sign in again after the server restarts.

Notifications appear in the student dashboard after the registrar saves a status change. The dashboard checks for updates every 10 seconds and shows the 20 most recent changes on sign-in, including updates made while the student was away. Older updates remain in the request history.

### Open the registrar dashboard

1. Run `npm run seed` if the demo accounts have not been created, then start the server with `npm start` if it is stopped.
2. Open http://127.0.0.1:3002. If you are signed in as a student, click **Sign out**.
3. Sign in with `registrar@must.ac.ug` and `TranscriptDemo!26`.
4. The app opens **Registrar workspace** automatically. Select a request in the **Review queue** to inspect it or update its status.

## Postman demonstration

1. Run `npm run seed`, then import the current `postman/Transcript_Tracker.postman_collection.json` for the updated demo emails.
2. Check the collection's `baseUrl` variable. The default is http://127.0.0.1:3002.
3. Run the collection in order. The login requests store bearer tokens and the creation request stores the request reference for subsequent calls.
4. For a short live demo, show requests 04–07, 10, 12–13 and 15–16. Run them in that order. Sign in as Alex Kato in the browser and refresh My requests to show the same request and its history.

The collection includes successful, unauthenticated, unauthorized, invalid, conflicting and cross-account requests. It creates a new fictional request on each run.

## API

Protected endpoints require the bearer token returned by sign-in. The collection stores it automatically. Requests with a body use `Content-Type: application/json`.

| Method and endpoint | Access | Result |
| --- | --- | --- |
| GET /api/health | Public | 200 and database status |
| POST /api/auth/register | Public | 201 for a new student account, or 400/409 |
| POST /api/auth/login | Public | 200 and session token, or 400/401/429 |
| GET /api/auth/me | Signed in | 200 and account details |
| POST /api/auth/logout | Signed in | 204 and session revoked |
| GET /api/requests | Signed in | Student's requests or staff queue |
| POST /api/requests | Student | 201 and request reference, or 400 |
| GET /api/requests/updates | Student | 200 and recent registrar status changes with notes |
| GET /api/requests/:id | Owner or staff | 200 and status history, or 404 |
| PATCH /api/requests/:id/status | Staff | 200, 400, 404 or 409 |

Status flow: Submitted → Under review → Ready or Rejected. Rejection requires a reason. Every status change and history entry are saved in one transaction.

## Project layout

- `server.js` starts the listener.
- `app.js` configures Express and mounts routers.
- `routes/` contains login and transcript request routes.
- `db.js` defines the schema and transaction handling.
- `auth.js` handles password verification, bearer sessions and role checks.
- `public/index.html` is the working page that Express serves. It uses `public/client.js` to send requests to the API.
- `design/Mockups.html` shows the sign-in, student and registrar designs with fixed sample records.
- `postman/` contains the collection and sample requests.

## Demonstration environment

The demo runs on one computer with a persistent SQLite database and fictional accounts. It covers requests, review and status history. Transcript generation, payments and integration with the university student information system are outside the project scope.

The recorded Newman run passed 18 requests and 22 assertions. [Verification results](postman/verified-results.json)
