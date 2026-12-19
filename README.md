# MyMedBridge 4.0 | Patient Portal

> Bridging Information. Empowering Care.

MyMedBridge is a patient-facing SMART on FHIR application designed to help individuals understand and organize their health information, support medication safety, and share a portable patient summary. It demonstrates how HL7 FHIR R4 interoperability can make clinical information more accessible to patients across care settings.

Developed by **Gerlinda Desrosiers** through the **HL7 International Break the Code** program.

**Educational prototype — synthetic patient data only. Not a medical device, clinical decision support system, or production patient portal.**

- **Launch application:** https://gerlindadesrosiers.github.io/MyMedBridge/launch.html
- **Application homepage:** https://gerlindadesrosiers.github.io/MyMedBridge/
- **Repository:** https://github.com/GerlindaDesrosiers/MyMedBridge
- **Health check:** https://gerlindadesrosiers.github.io/MyMedBridge/health.html

## Launch instructions

| Item | Configuration |
| --- | --- |
| First URL to open | [MyMedBridge SMART sign-in](https://gerlindadesrosiers.github.io/MyMedBridge/launch.html) |
| Sandbox | SMART Health IT R4 sandbox (`launch.smarthealthit.org`) |
| Launch mode | Patient standalone launch; the sandbox launch configuration uses type `3` |
| Manual settings | None required for the primary SMART connection; the configuration is in `launch.html` |
| Demo data | Synthetic sandbox patients only |

1. Open the launch URL.
2. Leave **General sandbox patients** selected and select **Continue to SMART Sign In**.
3. Follow the SMART sandbox's patient selection, authentication and authorization screens as presented.
4. On successful authorization, the browser returns to `index.html` and displays **MyMedBridge**, the patient's information and their available health record.
5. Explore medications, allergies, vitals, lab results and the other portal sections. Try entering a fictional appointment or patient-reported reading.
6. Under **My records**, select **Download patient summary PDF** to export available information.
7. Under **SMART Health Link**, confirm synthetic-data sharing, select **Create health link**, then **Generate QR code**. Copy the link or scan the QR code to open the summary viewer.

For the optional diabetes and multi-facility demonstration, select the synthetic **Abdul Koepp** record if available in the sandbox. The app recognizes that record by its name, gender and date of birth and adds a labeled, locally simulated diabetes scenario. Other patients display their retrieved sandbox information without this scenario. Patient availability depends on the sandbox.

If sign-in fails, return to the launch URL and start a new session. The health-check page verifies static hosting only; it does not verify authorization or external FHIR server availability.

## Requirement 1: Working app and clear purpose

**Intended users:** patients and caregivers exploring their own health information in a synthetic environment.

**Problem:** Patient health information may be difficult to interpret or spread across multiple care settings. Medication instructions, allergies, recent results and follow-up information may be hard to locate when patients need to discuss their care with another provider.

**Project objective:** Bring key clinical information into a patient-centered interface, encourage organized self-management and demonstrate the secure, standards-based exchange of a portable health summary.

| Feature | What the application demonstrates |
| --- | --- |
| Patient information | Name, gender, date of birth, age and source-record retrieval status. |
| Medication management | Active or on-hold prescriptions, documented instructions, user-selected dose times, taken/missed tracking and optional page-based alerts. |
| Health conditions | A limited clinical preview that prioritizes diagnoses and explicit medication-indication relationships; ICD-10-CM codes are displayed when supplied. |
| Vitals and labs | Recent readings, interpretation flags, familiar units and interactive chronological trends. |
| Patient-reported information | Temporary allergy entries, manually entered vital readings and medication administration logs, labeled as patient-reported where presented. |
| Diabetes demonstration | Labeled synthetic prescriptions, glucose and insulin logging, an educational emergency-injection recording workflow and simulated continuity-of-care records. |
| Appointments and personal planner | Personal appointments, reminders, calendar export, symptom journal, health goals, refill/preventive-care reminders and questions for providers. |
| Immunizations and allergies | Recent immunization history and available allergy/reaction information, with an allergy alert and editable patient-reported entries. |
| Continuity of care | A fictional primary care, emergency department and hospital journey with simulated encounters, results, medication reconciliation and discharge information (Abdul scenario only). |
| External FHIR connections | Read-only encounter retrieval from public HAPI FHIR and Firely R4 test servers using a server-specific synthetic patient ID. |
| My records | Patient summary PDF, health timeline and personal planner. |
| SMART Health Link | An encrypted IPS-style patient summary with a shareable viewer link and QR code. |

**Changes from the starter app:** The original project provided basic patient sign-in, a clinical summary and a SMART Health Link. MyMedBridge extends that foundation with a reorganized patient portal, medication tracking, patient-entered readings, accessible result formatting, trend visualization, appointment planning, PDF export, a simulated multi-facility care journey and independent external FHIR test-server requests.

## Requirement 2: FHIR data retrieval and use

The primary SMART connection retrieves records for the authenticated patient from the SMART Health IT FHIR R4 sandbox. The app assembles the patient summary in the browser rather than relying on a server-side `Patient/$summary` operation.

### Authenticated sandbox resources

| FHIR R4 resource | Request (GET) | Use in MyMedBridge |
| --- | --- | --- |
| `Patient` | `client.patient.read()` / `Patient/{id}` | Patient demographics and identity of the authenticated record. |
| `Condition` | `Condition?patient={id}&_count=100` | Documented diagnoses and other clinical conditions; prioritization of explicitly linked indications. |
| `AllergyIntolerance` | `AllergyIntolerance?patient={id}&_count=100` | Documented allergens, reactions and allergy alert. |
| `MedicationRequest` | `MedicationRequest?patient={id}&_count=100` | Prescription name, status, dosage instructions and medication tracker. |
| `Immunization` | `Immunization?patient={id}&_count=100` | Vaccination names, dates and statuses. |
| `Observation` | `Observation?patient={id}&_count=100` | Vital signs, laboratory results, interpretation flags and trends. |

The `loadSummary()` function reads the six resource types. `search()` follows the FHIR search Bundle's `next` links for up to 30 pages per resource, requests 100 results per page, retries a failed search once and records failed or incomplete retrieval. Pagination links must remain on the authorized FHIR server and within its base path.

The patient is identified from `client.patient.id`. Clinical resources are linked to a patient through reference fields such as `subject` or `patient`. Medication indication references and coded reasons are used to prioritize related conditions when the data supports that relationship. A medication name alone does not establish a diagnosis.

### Terminology and data presentation

- **LOINC:** Recognizes observation codes for vital signs and uses coded sections in the patient summary.
- **ICD-10-CM:** Displays condition codes when supplied by the source; does not assign missing diagnosis codes.
- **UCUM:** Represents units in locally constructed quantity fields. Recognized source units can be converted for patient-facing display, including Fahrenheit and pounds.
- **FHIR interpretation codes:** Render available high/low classifications without inventing a normal range.

### Patient-entered and simulated FHIR resources

| Resource | Origin and purpose |
| --- | --- |
| `Observation` | Locally constructed patient-reported blood pressure, glucose, heart rate and pain readings. |
| `MedicationAdministration` | Locally constructed entries for reported insulin or emergency medication administration. |
| `AllergyIntolerance` | Locally constructed entries from the patient-reported allergy form for export. |
| `Organization`, `Encounter`, `Observation`, `MedicationRequest`, `DocumentReference` | Locally constructed fictional facility records for the Abdul Koepp continuity-of-care scenario, available in an exported FHIR collection Bundle. |
| `Composition` and `Bundle` | Client-side assembly of an IPS-style FHIR document for the SMART Health Link, with references to included entries. |

These resources are constructed locally; they are not created or updated in the SMART sandbox. The simulated care journey is not evidence of real EHR integration. The document output has not been independently validated against the complete IPS implementation guide.

### External FHIR interoperability demonstration

| Public test server | Base URL | Request |
| --- | --- | --- |
| HAPI FHIR R4 | `https://hapi.fhir.org/baseR4` | `GET Encounter?patient={synthetic-id}&_count=20` |
| Firely R4 | `https://server.fire.ly/r4` | `GET Encounter?patient={synthetic-id}&_count=20` |

HAPI FHIR and Firely are independent FHIR implementations. The optional external panel retrieves test encounters from one selected public sandbox at a time. It accepts a server-specific synthetic patient ID and displays matching encounters, dates, encounter descriptions and statuses with their source.

The external request is unauthenticated, does not send the SMART access token or cookies, uses a 15-second timeout and shows only the first page. The selected facility name is a user-assigned label, not a verified facility identity. External results remain separate from the authenticated patient record and are excluded from the patient summary. Matching patients across organizations requires verified identity management; MyMedBridge does not automatically perform that matching or merge external records.

## Requirement 3: SMART workflow and settings

SMART on FHIR authorization is implemented with [`fhirclient.js` 3.0.1](https://docs.smarthealthit.org/client-js/), loaded through jsDelivr.

| Component | Implementation |
| --- | --- |
| Launch type | Patient standalone launch from `launch.html`; the request includes `launch/patient` to obtain patient context. |
| Issuer (`iss`) | `https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir`, constructed in `launch.html`. |
| Client ID | `my_web_app`, a public demonstration client identifier rather than a secret. |
| Redirect URI | `index.html`, resolving to `https://gerlindadesrosiers.github.io/MyMedBridge/index.html` on the deployed project site. |
| Authorization initiation | `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })` in `launch.html`. |
| Authorization completion | `FHIR.oauth2.ready()` in `index.html`, then `loadSummary(client)`. The SMART client library manages authorization discovery, authorization-code handling and the authenticated client session. |
| Patient context | `client.patient.id` restricts the clinical record searches to the signed-in synthetic patient. |
| FHIR requests | `client.patient.read()` and `client.request()` use the authenticated FHIR client. |
| Sign out | Clears browser `sessionStorage` and returns to the signed-out homepage. |

**Requested scopes in the current launch configuration:**

```text
launch/patient
openid
fhirUser
patient/Patient.read
patient/AllergyIntolerance.read
patient/Condition.read
patient/MedicationRequest.read
patient/Immunization.read
patient/Observation.read
patient/Appointment.read
patient/NutritionOrder.read
```

All requested clinical scopes are read-only. `Appointment` and `NutritionOrder` scopes are configured but the current application does not retrieve these resources. Appointment entries and the diabetes scenario's diet information are local features, not provider-confirmed appointments or nutrition orders from the EHR. The server ultimately determines which permissions are granted.

## Requirement 4: Accurate and understandable information

- Patient-facing headings, common laboratory names and written-out dates improve readability.
- Medication instructions are based on documented dosage information where available. Missing instructions display a message to confirm the prescription; on-hold prescriptions do not receive dose reminders.
- Displayed prescriptions are limited to five active or on-hold records; the condition preview is limited to five prioritized clinical conditions.
- The main vital and laboratory previews each display up to six items; vitals are deduplicated by measure, and empty blood pressure panels without readings are omitted.
- Numeric observations are formatted to one decimal place. Supported temperature and weight units are converted to familiar patient-facing units.
- Laboratory **H** (high) and **L** (low) flags appear in red and blue respectively, based on available interpretation data. Missing flags do not imply normal values.
- Health trends arrange readings from oldest to newest and identify the source of selected values. Unknown classification is presented separately from documented normal values. Trend points are shown in chronological order, not necessarily with proportional elapsed-time spacing.
- The immunization preview includes records dated within the last three years.
- Missing information is represented by messages such as **No records retrieved**, **Date not recorded**, or **Not supplied**. No retrieved records does not establish that a condition or allergy is absent.
- Retrieval failures and incomplete pagination are indicated separately from available data. The interface is a limited record preview, not a verified comprehensive history.
- Patient-entered readings and the simulated multi-facility scenario are distinguished from retrieved clinical information. Synthetic examples are not prescriptions, diagnoses or clinically verified records.

## Requirement 5: Responsible development

### Safety, privacy and data boundaries

- Use only synthetic test data. Never enter real names, patient identifiers, protected health information or actual medical records into this prototype or any of its public test connections.
- MyMedBridge reads authenticated FHIR resources; it does not write patient entries back to an EHR, send provider notifications or confirm medical appointments.
- The application is a public browser client with no client secret in its SMART launch configuration. The SMART client library handles session credentials; sign-out clears session storage. Tokens must never be shared, logged or committed to the repository.
- The app's personal entries are temporary and are not stored in a permanent patient database. Medication and appointment alerts operate only while the page is running, with device notifications depending on browser permissions and support.
- The optional external connections allow only the two configured public R4 base URLs, do not forward the SMART token, and do not merge results automatically.
- The Abdul Koepp scenario is an educational simulation layered on the selected synthetic record. Its local medication, diet, results and care journey are not clinical instructions or separately retrieved EHR records.
- The prototype is not validated for clinical use, medication dosing, emergency response, or treatment decisions. It does not replace a clinician, pharmacist, prescribed care plan or emergency service.

### Sharing and export limitations

- The SMART Health Link uses the public `api.vaxx.link` demonstration service to host the encrypted summary. Anyone with the generated link may access that summary; encryption does not make this a production-ready or HIPAA-compliant sharing service.
- The sharing confirmation is required before the app creates the encrypted link. The app includes available retrieved resources and local allergy, reading and medication administration entries in the export; it may also include labeled fictional continuity-of-care information.
- **Known UI documentation discrepancy:** the current patient-reported allergy section says those entries are not included in the shared summary, but `exportData()` currently includes them. Treat patient-reported allergies as shareable when generating a PDF or health link until the UI wording is corrected.
- Downloaded PDFs and exported FHIR/ICS files are separate files that remain on the user's device; sign-out does not remove files already downloaded or revoke links already created.
- The PDF export should be tested with emergency glucagon entries: its administration formatter currently assumes every administration has an insulin injection site and dose. That can cause an export error for an entry without those fields.
- Public sandbox availability, browser behavior and granted permissions can vary. This README documents the source implementation; it is not a claim that every live workflow has been independently tested.

## Requirement 6: "Kill the Clipboard" feature

MyMedBridge is patient-facing and demonstrates how patients can make relevant information portable rather than repeatedly copying their health history into a new form.

1. The app retrieves the authenticated patient's demographics, conditions, allergies, prescriptions, immunizations and observations.
2. `exportData()` collects source resources and supported patient-reported entries.
3. `ipsBundle()` creates an IPS-style FHIR document Bundle containing a `Composition` and resource entries. A preliminary status is used when retrieval is incomplete, has failed, or includes the synthetic diabetes scenario.
4. `createHealthLink()` requires synthetic-data sharing confirmation, generates a random 32-byte encryption key and encrypts the document using the `jose` library (JWE with `A256GCM`).
5. The encrypted file is sent to the public SHL demo API; the app creates a SMART Health Link containing its location and encryption key.
6. **Generate QR code** uses QRCodeJS to render the viewer link for scanning. The viewer URL carries the health link in its fragment.

The portable summary also has a separate PDF export. A recipient can review shared information without manually retyping the complete record. This prototype does not submit data to or automatically populate a receiving EHR's intake form, and the generated document does not establish verified clinical accuracy.

## Application architecture

```mermaid
sequenceDiagram
  actor P as Patient
  participant L as launch.html (GitHub Pages)
  participant A as SMART sandbox (authorization)
  participant I as index.html (MyMedBridge)
  participant F as SMART Health IT R4 FHIR
  participant X as HAPI or Firely R4
  participant H as SHL demo API
  participant V as Summary viewer

  P->>L: Open patient standalone launch
  L->>A: FHIR.oauth2.authorize() with patient scopes
  A-->>P: Patient sign-in and authorization
  A-->>I: Redirect with authorization response
  I->>A: FHIR.oauth2.ready() via client library
  A-->>I: Authenticated client and patient context
  par Read patient
    I->>F: GET Patient/id
    F-->>I: Patient
  and Read clinical records
    I->>F: GET clinical resources for patient ID
    F-->>I: FHIR search Bundles
  end
  I-->>P: Render personalized portal
  P->>I: Add temporary readings or medication entries
  I->>I: Construct local FHIR resources
  opt Optional external test encounter search
    P->>I: Select public sandbox and synthetic ID
    I->>X: GET Encounter without SMART token
    X-->>I: External test encounters
    I-->>P: Display separately, no identity merge
  end
  opt Download patient summary
    P->>I: Download PDF
    I-->>P: Patient summary PDF
  end
  P->>I: Confirm synthetic sharing and create health link
  I->>I: Assemble patient summary Bundle and encrypt
  I->>H: Create link and upload encrypted document
  H-->>I: Demo link information
  I-->>P: Viewer link and optional QR code
  P->>V: Open shared link
  V->>H: Retrieve encrypted summary
  H-->>V: Encrypted document
  V-->>P: Decrypt and display summary
```

## Technical stack

| Technology | Purpose |
| --- | --- |
| HL7 FHIR R4 | Resource model and RESTful clinical data exchange. |
| SMART on FHIR / `fhirclient.js` 3.0.1 | Standalone app authorization and authenticated patient data access. |
| HTML, CSS, JavaScript | Static browser-based application and patient interface. |
| GitHub Pages | Static hosting of the application. |
| HAPI FHIR and Firely R4 | Independent public test endpoints for encounter retrieval. |
| `jose` 4.15.5 | Browser-based encryption of the shared FHIR summary. |
| QRCodeJS 1.0.0 | QR code generation. |
| jsPDF 2.5.2 | Browser-based patient summary PDF generation. |

## Repository files

| File | Purpose |
| --- | --- |
| [`launch.html`](launch.html) | Patient standalone SMART authorization and sandbox configuration. |
| [`index.html`](index.html) | OAuth redirect target, FHIR retrieval, patient portal, tracking, simulation, export and health-link functionality. |
| [`style.css`](style.css) | Application stylesheet. Additional component styles are in `index.html`. |
| [`health.html`](health.html) | Static hosting check. |
| [`.nojekyll`](.nojekyll) | Direct serving of static site files on GitHub Pages. |

### Key functions in the source

| Function | Responsibility |
| --- | --- |
| `loadSummary()`, `search()` | Patient-scoped retrieval, pagination and error tracking. |
| `showSummary()`, `prioritizedProblems()`, `latestVitals()`, `renderLabs()` | Clinical filtering and patient-facing formatting. |
| `setupDoseTracker()`, `setupUpgrade()`, `refreshTrends()` | Dose tracking, personal entries, appointments and health trends. |
| `configureDiabetesProfile()`, `setupCareJourney()`, `setupDemoIdentity()` | Labeled fictional diabetes and care-transition scenario. |
| `setupExternalFHIR()` | Allowlisted public-server encounter retrieval. |
| `exportData()`, `downloadPDF()` | Export of source and supported locally entered information. |
| `ipsBundle()`, `createHealthLink()`, `drawQr()` | FHIR document construction, encryption, link sharing and QR rendering. |

## Future development roadmap

- Validate the generated summary against the IPS implementation guide and strengthen provenance of source vs. simulated or patient-reported resources.
- Improve export robustness, correct sharing-disclosure copy and add automated tests for missing, incomplete and unusual FHIR data.
- Refine SMART scopes to match used resources and further validate authorization behavior.
- Evaluate verified patient identity matching and permission-controlled multi-organization interoperability.
- Explore secure persistence, consent controls, link expiry/revocation and production-grade security and accessibility review before any real-world deployment.

## Publishing your own test copy

1. Fork this repository and keep the static files, including `.nojekyll`, in the repository root.
2. In GitHub **Settings → Pages**, choose **Deploy from a branch**, `main`, and `/(root)`.
3. Open `https://<owner>.github.io/<repo>/health.html` after deployment to check hosting.
4. Open `https://<owner>.github.io/<repo>/launch.html` to test the SMART launch. A different hosting URL or authorization environment may require corresponding SMART client and redirect-URI configuration.

## Acknowledgments and references

MyMedBridge was developed as part of the HL7 International **Break the Code** learning experience. It reflects an ongoing commitment to healthcare informatics, patient-centered digital health, medication safety and standards-based interoperability.

- [HL7 FHIR R4](https://hl7.org/fhir/R4/)
- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
- [SMART JavaScript client](https://docs.smarthealthit.org/client-js/)
- [SMART Health IT sandbox](https://launch.smarthealthit.org/)
- [International Patient Summary](https://hl7.org/fhir/uv/ips/)
- [SMART Health Links specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [HAPI FHIR public R4 test server](https://hapi.fhir.org/baseR4)
- [Firely public R4 test server](https://server.fire.ly/r4)

**Developer:** Gerlinda Desrosiers | HL7 International Break the Code participant
