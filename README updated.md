# CareSlot

CareSlot is a patient-facing prototype for people waiting for a specialist appointment. It lets patients set scheduling preferences, explore matching sample openings, review labs and vital signs, and create a snapshot link for a new specialist.

**Use synthetic data only.** Scheduling is simulated. The sharing link contains encoded, unencrypted health information and can be opened by anyone who has it.

## Open the app

- [CareSlot on GitHub Pages](https://wanjikukorir-byte.github.io/Care-Slot/)
- [Source repository](https://github.com/wanjikukorir-byte/Care-Slot)

### SMART sandbox launch

1. Open the [CareSlot home page](https://wanjikukorir-byte.github.io/Care-Slot/).
2. Select **Sign in with SMART**. This opens `launch.html` and starts a standalone patient launch with the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/).
3. Follow the sandbox sign-in and authorization prompts. Select a synthetic patient if the sandbox asks you to choose one.
4. After authorization, the browser returns to `index.html`. Look for the patient greeting, then expand **View health history** and choose **Vitals** or **Labs**.
5. Select a measurement and date. The trends dashboard displays matching dated blood glucose and pain score observations when available.

The sandbox determines which records are available. A patient may have no matching results. If the sign-in or Observation request fails, read the message on the page. The demo history can be visible while the request is pending or after a failure, so check the history and dashboard labels before interpreting values.

For a separate walkthrough of the interface, select **Explore the interactive demo** on the home page. This uses sample data and does not complete SMART authorization.

## Files

| File | Purpose |
| --- | --- |
| [launch.html](launch.html) | Starts the SMART standalone launch. |
| [index.html](index.html) | Receives the authorization return and displays the app, history, trends, and shared snapshot view. |
| [health.html](health.html) | Checks the static site connection. |

## Requirement 1 — Working app and clear purpose

CareSlot helps patients waiting for a specialist appointment explore how an earlier opening could fit their preferences. They can choose days, times, and location, save those choices in their browser, and review matching sample openings.

Beyond the SMART sign-in starter, CareSlot adds preference filtering, lab and vital history with measurement and date selectors, a blood glucose and pain score dashboard, and a snapshot sharing workflow.

Appointment details and openings are examples. CareSlot does not contact clinics, monitor live schedules, send notifications, or book or change appointments.

## Requirement 2 — FHIR data retrieval and use

CareSlot requests two FHIR R4 resource types from the SMART Health IT sandbox.

- `client.patient.read()` reads the `Patient` in the authorized patient context. The app uses the patient's name for the greeting and demographic fields for the snapshot.
- `client.request("Observation?patient=" + encodeURIComponent(patientId) + "&_count=100")` searches for `Observation` records using `client.patient.id`. The ID comes from the authorized client.

The app reads observation codes, categories, values, units, components, and dates. It groups recognized lab and vital records, orders selected measurements by date, and uses matching glucose and pain observations for the dashboard. The current implementation processes the first returned search page.

The appointment examples and preference filtering use local data. A future clinic connection could use `Appointment`, `Schedule`, and `Slot` to find potential earlier openings and follow the clinic's supported booking process. The original appointment should remain active until the clinic confirms a replacement.

## Requirement 3 — SMART workflow and settings

The app uses the [FHIR client JavaScript library](https://www.npmjs.com/package/fhirclient) version 3.0.1 from a CDN.

| Setting | Current configuration |
| --- | --- |
| Launch type | Standalone patient launch, started from CareSlot. The sandbox supplies the patient context during authorization. |
| FHIR server | `iss: sandboxIss` in `launch.html` builds the SMART Health IT R4 simulator FHIR base URL. The client discovers the server's SMART authorization configuration from that base URL. |
| Client ID | `my_web_app` is the public app identifier used with the sandbox. |
| Redirect URI | `index.html` resolves to the deployed page's full URL. The authorization server must accept that redirect URI. |

The requested scope string is

```text
launch/patient openid fhirUser patient/Patient.read patient/Observation.read
```

`launch/patient` requests patient context. `openid` and `fhirUser` request user identity information. The two patient scopes request access to read Patient and Observation data. The server decides which permissions to grant.

1. `FHIR.oauth2.authorize()` in `launch.html` starts authorization and redirects the browser to the sandbox.
2. After authorization, the server returns the browser to `index.html` with an authorization code.
3. `FHIR.oauth2.ready()` handles the return and token exchange when needed. The library prepares an authorized client.
4. CareSlot uses that client to read the Patient and request the patient's Observations.

See [SMART App Launch](https://hl7.org/fhir/smart-app-launch/) for the protocol.

## Requirement 4 — Accurate and understandable information

The history view uses measurement names, dates, values, and units when available. The dashboard orders matching readings by date. Missing values and empty selections receive text messages. A missing record does not establish that a patient has no condition.

The app labels demo readings as samples. When the Observation request fails, the history note explains that sample history is shown. Scheduling examples are labeled as samples. The dashboard presents recorded values and does not diagnose conditions or recommend treatment.

## Requirement 5 — Responsible development

Use only synthetic sandbox or demo data for development, screenshots, and recordings. Keep passwords, authorization codes, access tokens, and secrets out of the repository and submitted materials. The app uses a public client ID without embedding a client secret. The FHIR client library handles authorized requests in the browser.

The app has no clinic scheduling connection. Available history depends on the sandbox and the first Observation search page. The health link is an unencrypted prototype and should never contain real patient information.

## Requirement 6 — Kill the Clipboard

The patient can select **Create health link** at the bottom of the app. CareSlot builds a link containing the name, gender, birth date, and up to 12 recent dated lab and vital readings. The QR code encodes the link when it fits. **Copy link** provides another way to open it.

To demonstrate, use **Explore the interactive demo**, create the link, then open it in a separate browser window. The recipient sees a read-only **Shared health snapshot**. This illustrates how a specialist could review information already supplied by the patient and reduce repeated intake entry.

This is a custom CareSlot link. It does not implement the SMART Health Links standard. The URL contains encoded, unencrypted data. Anyone with the link can view it, and clearing it from the page does not revoke copies. Future work would add secure, time-limited access and appropriate sharing controls.

## Submission preparation

Before submitting, follow the SMART launch steps above and confirm the deployed app returns to the patient view. Record the working app and source code in OBS Studio, covering Requirements 1–6 with synthetic data. Aim for 6–8 minutes and keep the complete recording within 10 minutes. Upload it to YouTube and confirm reviewers can watch it without requesting access.

Submit the app URL, repository URL, and accessible YouTube URL. Keep this README in the repository alongside the source shown in the recording.
