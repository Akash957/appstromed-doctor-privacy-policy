# AppstroMed Doctor – Privacy Policy

Last Updated: December 23, 2026

AppstroMed Doctor is a healthcare application provided by APPSTRICE TECHNOLOGIES for authorised doctors and healthcare professionals affiliated with participating hospitals and clinics. This Privacy Policy explains how information is collected, used, processed, shared, and protected when you use the AppstroMed Doctor mobile application.

## 1. Account Access and Eligibility

Doctor accounts are provisioned and managed exclusively by your affiliated hospital or authorised hospital administrator. The app does not offer public self-registration. Doctors sign in using their assigned Hospital Code, Email Address, and Password. Password resets and profile updates are managed through your Hospital Administrator.

AppstroMed Doctor is intended solely for authorised adult healthcare professionals (18 years and older) and is not directed to children.

## 2. Information We Collect and Process

Depending on your hospital's configuration and the features you use, the app collects and processes the following categories of information:

### a. Doctor Account and Professional Information
- Account credentials used for sign-in (Hospital Code, email address, and password).
- Professional profile details synced from your hospital, including Doctor ID, full name, email address, phone number, medical qualifications, registration number, speciality, consultation fees, clinic address, availability settings (OPD, telemedicine, indoor), profile photo, and affiliated hospital details (hospital name, code, and ID).

### b. Patient, Appointment, and Clinical Information
To enable clinical workflows, authorised doctors may view, create, or update:
- Patient details associated with assigned appointments (name, phone number, age, gender, and visit history).
- Appointment details (appointment ID, date, time, consultation type, booking mode, status, fee/payment status, and patient-reported symptoms or reason for visit).
- Prescriptions and clinical records (diagnosis, consultation notes, prescribed medicines with dosage/frequency/duration/instructions, medical advice, follow-up dates, digital signature or handwritten prescription pad drawings, generated prescription PDFs, and uploaded prescription images or PDF attachments).
- Video consultation logs (session ID, video provider, call start/end times, duration, and completion status).

### c. Device, Session, and Notification Information
- An app-generated installation device identifier, platform (Android or iOS), and app version.
- Firebase Cloud Messaging (FCM) push notification token used to deliver appointment alerts and incoming video consultation notifications.
- Authentication session tokens (JWT) and expiry timestamps.
- Optional "Remember Me" sign-in information stored locally on your device if you enable it.
- Recent in-app notification history (up to 50 alerts stored locally) and display preferences (selected language, currency, and light/dark theme).

AppstroMed Doctor does not track your GPS location and does not include third-party advertising or marketing tracking SDKs.

## 3. How We Use Information

We process information strictly to operate and support the AppstroMed Doctor service, including to:
- Authenticate doctors and verify hospital affiliation.
- Display dashboards, schedules, patient lists, and appointment histories.
- Conduct real-time audio/video consultations and display incoming consultation call alerts.
- Create, issue, view, download, and share official digital prescriptions and clinical notes with patients.
- Deliver push notifications, local alerts, and real-time consultation status updates.
- Maintain app reliability, prevent unauthorised access, and comply with applicable healthcare and legal obligations.

## 4. App Permissions

Depending on the features you use, AppstroMed Doctor may request the following device permissions:

- Camera: Used for live video consultations with patients and for capturing photos of handwritten prescriptions.
- Microphone & Audio Settings: Used for transmitting voice during live video consultations and managing speakerphone/earpiece audio routing.
- Notifications & Full-Screen Call Alerts (Android) / VoIP & Background Notifications (iOS): Used to deliver real-time appointment updates and native incoming call screens (including on the lock screen) when a patient joins or initiates a video consultation.
- Phone / Call Management & Foreground Services (Android): Used to integrate incoming and active video consultations with the device's native call interface (CallKit / Android Telecom) and keep calls connected reliably.
- Bluetooth (Android): Used solely to route consultation audio to connected Bluetooth headsets or earpieces.
- Photos, Media, and Files / Storage: Used only when you choose to upload a prescription image or PDF from your device, or save/open generated prescription PDFs.
- Network & Internet Access: Used to check connectivity and communicate securely with hospital servers and video consultation services.

You can review or revoke permissions at any time in your device settings. Disabling Camera, Microphone, or Notification permissions may prevent video consultations or incoming call alerts from functioning properly.

## 5. Video Consultations

AppstroMed Doctor supports real-time audio and video consultations using the video provider configured by your hospital—natively in-app via Agora or ZegoCloud, or by launching hospital-configured external meeting links (such as Jitsi, Google Meet, or Zoom) in an external app or browser.

During a consultation, real-time audio/video streams, short-lived server-issued access tokens, participant join/leave status, and call metadata (session ID, timestamps, and duration) are processed to connect and manage the session.

Recording: The AppstroMed Doctor mobile application does not record audio or video locally on your device. Whether server-side/cloud recording is enabled depends on your hospital's backend configuration (visible inside the app under Profile -> Video Consultation Policy). By default, recording is disabled; if a hospital enables server-side recording, participant notice, consent, storage, and retention are governed by that hospital's policies and applicable healthcare laws.

## 6. Data Sharing and Third-Party Service Providers

We do not sell personal or clinical data. Information is shared only as necessary to provide the healthcare service:

- Patients and Affiliated Hospital Personnel: Clinical notes, appointment statuses, and issued prescriptions are accessible to the relevant patient and authorised personnel of your affiliated hospital.
- Cloud Hosting & Storage Providers: Backend APIs and media/prescription files are hosted using cloud infrastructure and media delivery providers (such as Vercel and Cloudinary). Authentication tokens are never sent to third-party CDN URLs.
- Push Notifications: Google Firebase Cloud Messaging (FCM) processes device push tokens and alert payloads to deliver notifications and incoming call triggers.
- Real-Time Audio/Video Providers: Agora and ZegoCloud (or an external meeting provider configured by your hospital) process audio, video, room/channel identifiers, user display names/IDs, and connection telemetry required to establish and maintain calls.
- Legal and Regulatory Disclosures: Information may be disclosed if required by applicable law, court order, or lawful regulatory request.

## 7. Data Security

We implement technical and organisational safeguards to protect information handled by the app:
- Encryption in Transit: All communication between the app and backend APIs (including sign-in, patient/appointment data, prescriptions, and real-time event streams) is encrypted over HTTPS/TLS using Bearer JWT authentication.
- Protected On-Device Storage: Authentication tokens and optional "Remember Me" passwords are stored using OS-level encrypted storage (Android Keystore / iOS Keychain).
- Session & Access Controls: Access is restricted to hospital-provisioned accounts with short-lived tokens for video consultations. Signing out or session expiration automatically clears authentication tokens, cached profile/hospital data, and local notification history from the device, and unregisters the device from push notifications.

While we take reasonable measures to protect data, no method of electronic transmission or storage is completely secure. Doctors are responsible for keeping their devices secured with a screen lock and maintaining the confidentiality of their credentials.

## 8. Data Retention and Account Deletion

- On-Device Data: Signing out clears stored session tokens, cached profile/hospital data, and local notification history from your device and unregisters the device from push alerts. Uninstalling the app removes remaining local app data.
- Hospital & Clinical Records: Because AppstroMed Doctor operates on behalf of your affiliated hospital, appointment logs, consultation records, and issued prescriptions are retained on hospital/platform servers in accordance with your hospital's data retention policies and applicable Indian healthcare and legal record-retention requirements.
- Account Deactivation & Data Deletion Requests: Because doctor accounts are managed by hospitals rather than self-registered, accounts cannot be permanently deleted directly inside the app. To deactivate your doctor account, correct account details, or request deletion of personal account data, please contact your Hospital Administrator or email APPSTRICE TECHNOLOGIES at appstrice.seo123@gmail.com. We will coordinate with your affiliated hospital to process verified requests within a reasonable timeframe, subject to clinical and legal record-retention obligations.

## 9. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect changes in our app, service providers, or legal requirements. Updated versions will be posted with a revised Last Updated date and made available inside the app under Settings -> Privacy Policy.

## 10. Contact Us / Grievance Contact

If you have questions, concerns, or requests regarding this Privacy Policy or your data, please contact:

APPSTRICE TECHNOLOGIES
PIPILAI, JAGADISHPUR HAT, Howrah, West Bengal 711114, India
Email: appstrice.seo123@gmail.com
