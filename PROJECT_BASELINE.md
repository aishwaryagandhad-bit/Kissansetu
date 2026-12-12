# KissanSetu AI — Current Project Baseline

Inspected: 2026-11-24  
Scope: documentation and non-destructive baseline tests only. No application code or design was changed for this inspection.

## Project structure

```text
index.html                         Active page entry point
css/
  style.css                        Opening screen and language/role selection styles
  app.css                          Login, registration, and dashboard styles
  style.screen1.before-screen2.css Historical opening-screen stylesheet
  style.before-complete-app.css    Pre-application stylesheet snapshot
js/
  script.js                        Opening scene, Screen 2, translations, flow handoff
  app.js                           Login, OTP, registration, dashboards, local data
  script.screen1.before-screen2.js Historical opening-screen script
  script.before-complete-app.js    Pre-application script snapshot
assets/
  images/                           Currently empty; opening image is embedded in JS
  video/                            Currently empty; optional loop videos are referenced
index.backup.html                   Original opening-screen backup
index.screen1.before-screen2.html  Screen 1 snapshot before Screen 2
index.before-complete-app.html     Page snapshot before the app flow
PROJECT_BASELINE.md                This document
```

There is no package manifest, build configuration, test framework, backend, or database. The page is served as static files. `index.html` loads the active CSS and JavaScript files above. The historical snapshots are not loaded by the active page.

## Technology and runtime

- HTML, CSS, and vanilla JavaScript; no frontend framework.
- Canvas 2D and WebGL render and animate the opening farm scene.
- The farm image is embedded as a Base64 data URL in `js/script.js`.
- The opening logo and the smaller selection/app marks are inline SVG.
- Google Fonts supplies Cormorant Garamond, Inter, and Noto Sans fonts for the supported scripts. Font delivery therefore depends on network access.
- The optional video background references `assets/video/farm-loop.webm` and `assets/video/farm-loop.mp4`.
- The opening and selection screens retain the original forest/gold styling. The later app screens use the cream/forest palette in `css/app.css`.

## Current application flow

1. Opening screen displays the animated logo, text, and farm scene. “Skip intro” reveals the opening content immediately.
2. “Explore KissanSetu” transitions to a single screen that combines language and role selection.
3. Continue is disabled until Farmer/Seller or Buyer is selected.
4. Continue opens the mobile login page. The Create Account link also asks for the mobile number and uses the OTP step.
5. A frontend-generated development OTP is shown on screen. There is no SMS delivery.
6. After OTP verification, a matching locally stored user (mobile number plus role) goes to that role’s dashboard; otherwise the matching short registration form appears.
7. Farmer and Buyer dashboards have role-specific bottom navigation.
8. Back from login returns to selection; back from selection returns to the opening screen. Language and role remain stored.
9. After a reload, the opening screen is shown first. Continuing with a role that matches the saved current user opens that dashboard without asking for OTP again.

## Implemented baseline

### Opening and selection

- Opening animation, intro skip, background fallback, SVG logo, pointer/resize handling, and reduced-motion behavior are present.
- Language and role selection work, and Screen 2 translations are defined for English, Kannada, Hindi, Telugu, Tamil, Malayalam, and Marathi.
- Selection and translation state can be restored from local storage.

### Login, OTP, and registration

- Indian mobile number format is checked as a 10-digit number beginning with 6–9.
- A temporary six-digit OTP is generated in JavaScript and displayed as development-only.
- OTP entry, resend countdown, and mobile edit/back actions are implemented.
- Farmer registration asks for name, village/town, district, and state. Buyer registration asks for name, city/district, and state, with business/shop name optional.
- Existing-user matching and local registration are implemented.

### Farmer dashboard

- Home, My Crops, Market, Opportunities, and Profile tabs are present.
- Crops can be created, edited, and deleted locally.
- No default crops, prices, buyers, or AI recommendations are inserted.
- Market and selling data use empty states until a real service is connected.

### Buyer dashboard

- Home, Search Crops, My Requirements, Connections, and Profile tabs are present.
- Buyer requirements can be created, edited, and deleted locally.
- Farmer connections use an empty state until connected to real data.
- Crop categories are currently static labels; crop search is not connected to farmer crops or a service.

## Local storage and data shapes

All of these values are stored in the browser’s `localStorage`; they are not sent to a server. OTP is held in JavaScript memory and is not stored under these keys.

| Key | Current value shape |
|---|---|
| `kissanLanguage` | Language name string, e.g. `"English"` or `"Kannada"` |
| `kissanRole` | `"Farmer / Seller"` or `"Buyer"` |
| `kissanUsers` | Array of user records |
| `kissanUser` | Current user record |
| `kissanCrops` | Array of crop records |
| `kissanRequirements` | Array of buyer requirement records |

User records contain `name`, `mobile`, `role`, `state`, `district`, `business`, and `village`. Some properties are empty for the role that does not use them.

Crop records contain `id`, `mobile`, `name`, `variety`, `quantity`, `unit`, `price`, `harvestDate`, `village`, `district`, `state`, `quality`, and `notes`. Quantity and price are stored as strings.

Requirement records contain `id`, `mobile`, `crop`, `quantity`, `grade`, `delivery`, and `price`. The ID uses `crypto.randomUUID()` where available, with a timestamp fallback.

The app reads and writes these records locally. Browser tests confirmed crop and requirement records survive page reload and can be retrieved through their dashboard tabs. The app does not currently define a versioned schema or migration mechanism.

## Real services versus prototypes

**Real in the browser:** input validation, screen transitions, local state, local CRUD, local persistence, empty-state rendering, Canvas/WebGL visuals, and font requests to Google Fonts.

**Prototype-only:** login identity, generated OTP, registration, role-specific user records, crop/requirement storage, crop search, market data, buyer/farmer connections, and recommendations. No authentication provider, OTP/SMS gateway, API, market feed, recommendation engine, or server-side database is connected. Local records are plain browser data and should not be treated as secure or shared user accounts.

## Baseline tests performed

Tests were performed in a local browser preview at desktop size and at 390×844 mobile size. Temporary QA records were removed from the test browser’s local storage after testing.

| Test | Result |
|---|---|
| JavaScript syntax (`node --check js/script.js` and `node --check js/app.js`) | Passed |
| Opening screen, skip intro, and Explore transition | Passed |
| Language/role selection, selection-to-opening back, and selection-to-login flow | Passed |
| Hindi language and Buyer role retained when navigating back and re-entering | Passed |
| Invalid mobile number validation | Passed; invalid entry was rejected |
| Development OTP, registration, and Farmer dashboard | Passed |
| Farmer crop create, edit, delete, local storage write, and reload retrieval | Passed |
| Farmer Market and Opportunities navigation | Passed; empty states shown, not fabricated data |
| Buyer registration and dashboard | Passed |
| Buyer requirement create, edit, delete, local storage write, and reload retrieval | Passed |
| Buyer Requirements navigation | Passed; saved requirement displayed |
| Mobile dashboard width at 390×844 | No horizontal overflow observed |
| JavaScript uncaught page errors during browser tests | None observed |
| Local server response for active page | HTTP 200 |
| Missing resources | Optional video requests returned 404; see known issues |

There is no automated test suite. These results are manual browser checks and JavaScript syntax checks, not a production or backend integration test.

## Phase 2 consistency fixes

The reported frontend issues have been addressed without a redesign or backend integration:

- Buyer Home and My Requirements now use the same localStorage-backed requirement list, including edit and delete actions.
- App and opening-screen text now covers the remaining visible and accessible labels in English, Kannada, Hindi, Telugu, Tamil, Malayalam, and Marathi; the mixed-script Kannada resend wording was corrected. OTP resend clears entered digits and its prior validation message.
- Malformed or wrongly shaped JSON records are kept intact, shown through a localized recovery notice, and blocked from writes until repaired. Failed writes are surfaced instead of showing success.
- Screen visibility now synchronizes `aria-hidden` and `inert`; the duplicate `<main>` was removed.

Phase 2 checks: `node --check` passed for both JavaScript files. Manual browser tests covered all seven language selections on Screen 2, dashboard and profile, localized OTP errors, Kannada registration labels and validation, language/role persistence through back navigation, Buyer Home saved requirements, OTP resend clearing, malformed requirement data preservation, and 390×844 mobile layout with no horizontal overflow. The recovery notice did not block navigation or overwrite malformed data. Optional missing video requests still produce 404s; the existing still-image fallback continues to work.

## Known issues and remaining work

1. **Optional video assets are absent.** The browser requests both configured video paths for both video elements, producing 404 console errors. The still-image fallback works. Add the actual licensed clips later or change the optional-video loading behavior in a separately approved implementation phase.
2. **Buyer crop search is not connected to crop data.** Search displays a placeholder state rather than searching locally stored farmer crops or a real service. Category labels are not filters.
3. **No production authentication or server persistence.** The current local OTP and local storage are development prototypes; real SMS verification, authorization, shared accounts, and server-side validation are future work.
4. **No build, lint, or automated test configuration** is currently present.

## Suggested next phases

1. Define real crop search and shared farmer/buyer data requirements.
2. Specify API and database contracts before integration.
3. Replace the development OTP and browser-only user storage with a real authentication/backend flow.
4. Integrate verified market data and recommendation services; retain clear empty states when real data is unavailable.
5. Add deployment, monitoring, and production-readiness checks.

The Phase 1 baseline is preserved above; the defects listed as fixed were addressed during Phase 2.
