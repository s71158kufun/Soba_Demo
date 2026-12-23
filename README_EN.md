# SoBa X NTPU

SoBa X NTPU (北大漂流書櫃) is a campus exchange web application for National Taipei University. It allows students to give away books, exchange books, and post or claim lost-and-found items. The project is a Software Engineering course prototype developed by Group 5, not an official university service.

**Live demo:** [SoBa X NTPU on GitHub Pages](https://kurfun.github.io/Soba_Demo/)

## Features

- **Book Drift Shelf:** Post a book for free, manage the listing, and mark it as given away.
- **Book Swap:** List a book and specify the book wanted in return.
- **Lost & Found:** Post a found item, specify its custody location, and accept or decline a claim.
- **Search and filters:** Search listings by keyword and filter by type, category, location, and status.
- **Requests and notifications:** View sent and received requests and update their status.
- **Reporting and moderation:** Report inappropriate listings; administrators can review reports and hide or restore listings.
- **Image uploads:** Attach a photo to a listing. The client resizes images before upload.
- **Campus navigation:** Open Google Maps directions for supported handoff locations and custody units.
- **Bilingual interface:** Switch between Traditional Chinese and English. The language preference is retained locally; user-entered content is not automatically translated.

## Technology and architecture

| Component | Technology |
| --- | --- |
| Frontend | Vue 3, TypeScript, Vite, Vue Router |
| Shared campus state | Vue reactive state in `src/campus/store.ts` |
| API client | Fetch API, REST-style endpoints, JSON and multipart form data |
| Full-system backend design | ASP.NET Core Web API, EF Core, SQL Server |
| Demo backend | Browser-side `demoServer.ts` and `MockApi` |
| Frontend testing | Vitest |
| Demo deployment | GitHub Pages |

The frontend supports two execution modes:

| | Demo mode | Backend-connected mode |
| --- | --- | --- |
| API handling | Simulated in the browser | HTTP requests to the SobaApi service |
| Listing and request data | Seeded data in browser memory | SQL Server in the full-system design |
| Login identity | `sessionStorage` | HttpOnly authentication cookie in the full-system design |
| Images | Data URLs in browser memory | Uploaded files and stored image paths |
| Backend service required | No | Yes |

The public GitHub Pages deployment uses demo mode. Changes made in the demo are temporary and reset when the page is reloaded. The demo does not provide server-side authorization or persistent database storage.

## Getting started

### Prerequisites

- Node.js 22.18 or later within the 22.x series, or Node.js 24.12 or later, as specified in `package.json`.
- npm.

The frontend was tested on Windows with Node.js v24.18.0 and npm 11.16.0.

### Run the demo locally

Open a terminal in the project directory containing `package.json`.

```sh
npm ci
npm run dev:demo
```

Open the local URL displayed by Vite (normally `http://localhost:5173/Soba_Demo/`). This mode does not require a backend service or database.

### Demo accounts

| Account | Password | Role |
| --- | --- | --- |
| `alice` | `alice123` | Student |
| `bob` | `bob123` | Student |
| `admin` | `admin123` | Administrator |

These are demonstration accounts only. Do not enter a real university password or other private information. A guest sign-in option is also available.

Students can give away or exchange books, post found items, submit requests, and report listings. Guests receive a new temporary identity at each sign-in and may post giveaway and lost-and-found listings and upload pictures; they cannot post book swaps, make requests, or report listings. Listing owners and administrators can manage listings, while only the owner may accept or decline a request. Administrators have additional moderation controls.

When demonstrating a multi-user workflow, sign out and sign in as another account **in the same browser tab without reloading** to preserve temporary demo data.

### Connect to the backend

The frontend can also be run against the separate `SobaApi` backend service. Start the backend using its own setup instructions before starting the frontend.

The default API base URL is `http://localhost:5136`. To use a different backend, set `VITE_API_BASE` before starting or building the frontend (for example, through a local Vite environment configuration). The backend must allow the frontend origin through its CORS configuration and support cookie-based authentication.

```sh
npm ci
npm run dev
```

For a backend-connected production build:

```sh
npm run build
```

The ASP.NET Core service setup, SQL Server configuration, and backend test instructions are outside the scope of this frontend README. This README documents the frontend and standalone demo; it does not establish that a new backend installation has been deployed or tested.

## Pages and usage

| Route (relative to the application base) | Purpose |
| --- | --- |
| `/` | Landing page and entry point |
| `/login` | Account or guest sign-in |
| `/app` | Campus application; redirects unauthenticated users to sign-in |

A typical workflow is:

1. Sign in as Alice and create a Book Drift Shelf listing.
2. Return to the listing board and confirm that the new item appears.
3. Sign out and sign in as Bob without reloading the page.
4. Search for the listing, open its details, and submit a request.
5. Sign in again as Alice and accept the request.
6. Confirm that the listing is marked as given away and the request status is updated.

For a book swap, the requester must specify the book offered in exchange. For a lost-and-found claim, the requester must describe identifying features. Owners can review requests in the listing details and notification page.

## Testing and build verification

Run the automated tests:

```sh
npm test
```

Run the TypeScript checks and build the standalone demo:

```sh
npm run build:demo
```

Preview the built demo locally:

```sh
npm run preview
```

### Frontend validation results

The following results were recorded on December 23, 2026, using Vitest v5.1.0.

| Test file | Passed | Failed |
| --- | ---: | ---: |
| `src/campus/api.test.ts` | 36 | 0 |
| `src/campus/demoServer.test.ts` | 10 | 0 |
| `src/campus/listingApi.test.ts` | 11 | 0 |
| `src/campus/locations.test.ts` | 3 | 0 |
| **Total** | **60** | **0** |

All four test files passed (60/60). The recorded test run took 732 ms. The demo build also passed TypeScript checking and Vite v8.3.8 bundling; Vite transformed 65 modules and completed bundling in 656 ms.

Manual demo checks confirmed listing creation and display, blank-title validation, keyword search and filters, request submission and acceptance, the closed listing state, and the administrator's reporting interface. The hide/restore outcome, full backend integration, and database persistence were not revalidated in this test run. The separate backend test suite is not included in the 60 frontend tests.

For optional development checks, `npm run type-check` runs the type checker. The configured `npm run lint` and `npm run format` scripts can modify source files; review changes before committing them.

## Project structure

```text
src/
  views/                  Landing and login pages
  router/index.ts         Page routing and authentication guard
  components/             CAPTCHA and language controls
  campus/
    components/           Listing, notification and moderation views
    store.ts              Shared reactive state
    types.ts              Data types, categories, statuses and locations
    http.ts               API adapter and demo-mode selection
    authApi.ts            Authentication API client
    listingApi.ts         Listing, request and reporting API client
    demoServer.ts         Browser-side REST simulation
    api.ts                Mock data and business rules
    imageResize.ts        Client-side image resizing
    *.test.ts             Frontend automated tests
  i18n.ts                 Interface translations
  base.css                Global styles
  style.css               Landing page styles
  theme.css               Landing and login theme
  campus/campus.css       Campus application styles
```

The campus and landing page styles are scoped separately through the PostCSS configuration. In bilingual mode, categories and locations are translated for display, while their stored values and user-entered text remain unchanged.

## API overview

The frontend API client uses the `/api` prefix. The following are the 17 operations implemented in the client and simulated by demo mode.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/auth/login` | Account sign-in |
| POST | `/api/auth/guest` | Create a guest identity |
| POST | `/api/auth/logout` | Sign out |
| GET | `/api/auth/me` | Restore the current identity |
| GET | `/api/listings` | Retrieve and filter listings |
| GET | `/api/listings/{id}` | Retrieve listing details |
| POST | `/api/listings` | Create a listing |
| PATCH | `/api/listings/{id}` | Update, close, reopen or moderate a listing |
| DELETE | `/api/listings/{id}` | Delete a listing |
| POST | `/api/listings/{id}/requests` | Submit a request |
| GET | `/api/listings/{id}/requests` | View requests for a listing |
| PATCH | `/api/requests/{id}` | Accept or decline a request |
| GET | `/api/me/requests` | View sent requests |
| GET | `/api/me/received-requests` | View received requests |
| POST | `/api/listings/{id}/report` | Report a listing |
| GET | `/api/reports` | View moderation reports |
| POST | `/api/uploads` | Upload an image |

The API adapter handles errors consistently and clears the frontend login state when an authenticated action returns 401. Listing images are transferred through the `image_url` field. The same client works with the standalone demo and the backend-connected configuration. Server-side behavior and the physical database schema should be checked against the backend documentation.

## Deployment

The public demonstration is hosted on GitHub Pages under the `/Soba_Demo/` base path. To build the demo for deployment:

```sh
npm ci
npm test
npm run build:demo
```

Publish the generated `dist/` directory. The project uses history-based routing, so the hosting configuration should serve the application entry point for unmatched application routes (for example, copying `index.html` to `404.html` for GitHub Pages).

If the repository has a GitHub Actions deployment workflow, configure GitHub Pages to use GitHub Actions and retain the demo-mode build command. Verify the workflow and release tag for the version being submitted before publishing.

## Known limitations and privacy

- The public demo is not connected to an active database. Reloading resets listings, requests, and reports to the initial data.
- Demo authentication and authorization are simulated in the browser and must not be treated as production security controls.
- The CAPTCHA is generated and checked on the frontend; server-side CAPTCHA verification is needed for production use.
- Use fictional content and demonstration accounts. Do not upload personal documents or images containing identifying information. Phone numbers and email addresses are rejected by the listing rules.
- Selected images are resized to a maximum dimension of 1024 pixels. The demo upload handler accepts JPEG, PNG, GIF and WebP and checks a 5 MB maximum upload size.
- Google Maps navigation and externally loaded fonts require network access.
- The dependency installation on December 23, 2026 reported nine moderate and one critical package vulnerabilities. The affected packages and runtime impact require review before production deployment. The original dependencies were not changed for the test run.
- No cross-group system integration or production deployment is included in this course prototype.

