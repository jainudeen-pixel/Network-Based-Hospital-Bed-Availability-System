[README.md](https://github.com/user-attachments/files/35565378/README.md)
# Network-Based Hospital Bed Availability System

**Final-year project | HTML, CSS, JavaScript, Firebase Authentication and Cloud Firestore**

## 1. Overview

CareConnect is a responsive web application concept that connects participating hospitals to a shared bed-availability directory. Patients can search hospital listings and submit requests. Hospital administrators can maintain bed inventory and process requests. Firestore listeners keep the directory updated as records change.

> Important: This is an academic demonstration, not a clinically validated or emergency dispatch service. Availability is self-reported by participating hospitals and can change at any time. A submitted request is not a confirmed admission. Users must contact the hospital directly and use local emergency services for urgent care.

## 2. Project structure

```text
network-hospital-bed-system/
├── index.html
├── styles.css
├── app.js
├── firebase-config.js
├── firestore.rules
└── README.md
```

## 3. Requirements

- A Google account
- A Firebase project
- A modern browser
- A local static web server (do not open `index.html` directly as a `file://` URL)

## 4. Firebase setup

1. Open https://console.firebase.google.com/ and create a project.
2. Add a Web App to the project.
3. Copy the Firebase web configuration into `firebase-config.js`, replacing all `YOUR_...` values.
4. In **Build → Authentication → Sign-in method**, enable **Email/Password**.
5. In **Build → Firestore Database**, create a database.
6. Open Firestore **Rules**, paste the contents of `firestore.rules`, and publish.
7. In **Project settings → General → Your apps**, confirm the web app config matches `firebase-config.js`.

## 5. Create a hospital administrator account

For this prototype, public sign-up intentionally creates patient accounts only. Do not allow a visitor to choose an administrator role.

1. In Firebase Authentication, add a user using **Add user** (email and a strong password).
2. Copy that user's UID.
3. In Firestore, create a collection named `users`.
4. Add a document whose document ID is exactly the administrator UID.
5. Add these fields:
   - `name` (string): Hospital Administrator
   - `email` (string): same email as the Authentication user
   - `role` (string): `admin`
   - `createdAt` (timestamp): current timestamp
6. Sign in through the app with that administrator account.
7. Open Dashboard and create the hospital profile. The profile is linked to the administrator account.

For a second hospital, create a separate Firebase Authentication account and matching `users/{uid}` document with `role: admin`. Each administrator can own one hospital in this starter version.

## 6. Run locally

The Firebase browser SDK is imported from Google's CDN, so internet access is required.

Using Python:
```bash
python -m http.server 5500
```
Then open http://localhost:5500

Alternatively use VS Code Live Server. Add your production domain to Firebase Authentication → Settings → Authorized domains before deployment.

## 7. Deploy with Firebase Hosting

Install Node.js, then install Firebase CLI:
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
```
Choose the existing Firebase project, set the public directory to the project folder (or a `public` folder containing these files), configure as a single-page app = No, and do not overwrite `index.html`. Then:
```bash
firebase deploy
```
Deploy Firestore rules using the Firebase Console or `firebase deploy --only firestore:rules` after initializing Firestore in the CLI.

## 8. How to use

### Patient
1. Create an account or sign in.
2. Search by hospital name, city or address.
3. Filter by bed category.
4. Select **Request a bed**, enter patient details and submit.
5. Contact the hospital directly; wait for its confirmation.

### Hospital administrator
1. Sign in using the administrator account created in Firebase Console.
2. Open Dashboard.
3. Create the hospital profile.
4. Add or update General, ICU, Emergency and Oxygen bed totals and occupied counts.
5. Review reservation requests and approve or reject pending requests.

Approving a request increases the occupied count by one in a Firestore transaction. This protects the count from simultaneous approval races for the same bed document.

## 9. Firestore data model

### `users/{uid}`
`name`, `email`, `role`, optional `hospitalId`, `createdAt`

### `hospitals/{hospitalId}`
`name`, `address`, `city`, `phone`, `description`, `adminId`, `createdAt`, `updatedAt`

### `beds/{bedId}`
`hospitalId`, `type`, `total`, `occupied`, `available`, `updatedAt`

### `reservations/{reservationId}`
`hospitalId`, `hospitalName`, `bedId`, `bedType`, `userId`, `patientName`, `patientPhone`, `note`, `status`, `createdAt`, optional `processedAt`, `processedBy`

## 10. Suggested project report sections

1. Abstract
2. Introduction
3. Existing system and limitations
4. Proposed system
5. Objectives and scope
6. Hardware and software requirements
7. System architecture
8. Module descriptions
9. Database design / Firestore schema
10. Implementation and screenshots
11. Testing and results
12. Limitations and future enhancements
13. Conclusion
14. References

## 11. Testing checklist

- Patient can register and sign in.
- Patient cannot create an administrator role through public registration.
- Hospital directory displays records from Firestore.
- Bed filters return the selected category.
- Administrator can create and edit only their linked hospital.
- Administrator can update bed counts with occupied <= total.
- Patient can submit a pending request.
- Administrator can view requests for their hospital.
- Approval increases occupied beds once; a second processing attempt is rejected.
- Rejected requests do not change bed counts.
- A signed-out visitor cannot submit a request.

## 12. Known prototype limitations and production recommendations

- Public read access to hospital and bed listings is intentional for this demo. Do not store private patient or clinical information in public documents.
- The rules are a starter baseline. Before real deployment, add stricter field validation, rate limiting/App Check, audit logs, verified hospital onboarding, data retention policies, privacy notices, monitoring, and security review.
- Reservation approval is a simple bed-count workflow, not a complete admission/clinical workflow. Cancellation, discharge, expiry, and bed assignment should be implemented before operational use.
- The browser currently reads the bed collection for a live public directory. For a large deployment, use indexed queries and carefully designed public availability documents rather than exposing unnecessary operational fields.
- A production system should use a trusted backend (e.g. Cloud Functions) for reservation state transitions and role assignment. Never grant admin privileges based only on client-side code.
