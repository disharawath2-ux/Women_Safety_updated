# Requirements Document

## Introduction

A mobile-first web application that enables users — especially women — to anonymously report harassment incidents, access emergency contacts, and find support resources. The application prioritizes user safety, privacy, and empowerment. No login or personal identification is required at any point. Reports are persisted securely on the server. An admin dashboard allows authorized personnel to review and export reports while preserving reporter anonymity.

## Glossary

- **App**: The harassment incident reporting web application described in this document.
- **Reporter**: A user who submits a harassment incident report.
- **Report**: A structured record of a harassment incident submitted by a Reporter.
- **Admin**: An authorized user who accesses the admin dashboard to review and manage Reports.
- **Panic_Button**: A UI control that immediately redirects the Reporter to emergency contact information.
- **Quick_Exit_Button**: A UI control that instantly hides the App from view to protect Reporter safety.
- **Location_Service**: The browser geolocation API used to auto-detect the Reporter's coordinates.
- **Evidence_Upload**: Optional image or file attachments submitted alongside a Report.
- **Support_Resource**: An entry describing an NGO, helpline, or counseling service.
- **Emergency_Contact**: A phone number for police, crisis helplines, or emergency services.
- **Chatbot**: An optional AI-powered conversational assistant that guides Reporters through the reporting process.
- **Locale**: A language and regional setting (e.g., English, Kannada) used to render App content.

---

## Requirements

### Requirement 1: Anonymous Incident Reporting

**User Story:** As a Reporter, I want to submit a harassment incident report without providing any personal information, so that I can report safely without fear of identification.

#### Acceptance Criteria

1. THE App SHALL provide a report submission form that does not require account creation or login.
2. THE App SHALL include a dropdown field for harassment type with at least the following options: Workplace, Public Place, Online, Domestic, and Other.
3. THE App SHALL include a text area for incident description with a minimum character limit of 10 and a maximum of 5000 characters.
4. THE App SHALL include an optional date and time field for when the incident occurred, defaulting to the current date and time.
5. THE App SHALL include an optional Evidence_Upload field that accepts image files (JPEG, PNG, GIF) and documents (PDF) up to 10 MB per file.
6. WHEN the Reporter submits the form with all required fields completed, THE App SHALL store the Report in persistent storage and display a confirmation message within 3 seconds.
7. IF a required field is missing when the Reporter attempts to submit, THEN THE App SHALL highlight the missing field and display a descriptive inline error message without clearing other field values.
8. IF the Evidence_Upload file exceeds 10 MB or is an unsupported format, THEN THE App SHALL display an error message identifying the file and the reason for rejection before submission.
9. THE App SHALL NOT collect, store, or transmit any personally identifiable information (PII) such as name, email address, phone number, or device fingerprint as part of the Report.

---

### Requirement 2: Location Auto-Detection

**User Story:** As a Reporter, I want my location to be auto-detected, so that I can include incident location without manually typing an address.

#### Acceptance Criteria

1. THE App SHALL display a "Detect My Location" control on the report form.
2. WHEN the Reporter activates the "Detect My Location" control, THE Location_Service SHALL request browser geolocation permission and, upon grant, populate the location field with the detected coordinates or a reverse-geocoded address within 5 seconds.
3. IF the Reporter denies geolocation permission, THEN THE App SHALL display an informational message and allow the Reporter to enter a location manually or leave the field empty.
4. IF the Location_Service fails to obtain coordinates within 5 seconds, THEN THE App SHALL display an error message and allow the Reporter to enter a location manually.
5. THE App SHALL treat the location field as optional; THE App SHALL allow Report submission when the location field is empty.
6. THE App SHALL NOT store raw GPS coordinates in a way that could be used to identify the Reporter's home or workplace.

---

### Requirement 3: Data Persistence

**User Story:** As an Admin, I want submitted reports to be stored reliably, so that I can review them later without data loss.

#### Acceptance Criteria

1. WHEN a Report is successfully submitted, THE App SHALL persist the Report to a server-side data store within 3 seconds.
2. THE App SHALL assign each Report a unique, non-sequential identifier that does not encode submission time or Reporter identity.
3. WHILE the server-side data store is unavailable, THE App SHALL display an error message to the Reporter and SHALL NOT silently discard the Report.
4. THE App SHALL retain Reports in the data store until an Admin explicitly deletes them.
5. THE App SHALL store Reports in a format that preserves all submitted fields including harassment type, description, optional location, date/time, and Evidence_Upload references.

---

### Requirement 4: Emergency Help Section

**User Story:** As a Reporter, I want to see emergency contact numbers and call them with one tap, so that I can get immediate help during or after an incident.

#### Acceptance Criteria

1. THE App SHALL display an Emergency Help section accessible from the main navigation without requiring any form submission.
2. THE App SHALL list at least three Emergency_Contacts including a police number, a national women's helpline, and a crisis counseling line.
3. WHEN the Reporter taps a one-click call control next to an Emergency_Contact, THE App SHALL initiate a phone call to that number using the device's native calling capability.
4. THE App SHALL display each Emergency_Contact with a name, phone number, and a brief description of the service.
5. THE App SHALL render the Emergency Help section in a visually distinct style that communicates urgency without causing alarm.

---

### Requirement 5: Support Resources Page

**User Story:** As a Reporter, I want to browse NGOs, helplines, and counseling services, so that I can find ongoing support after an incident.

#### Acceptance Criteria

1. THE App SHALL provide a Support Resources page listing at least five Support_Resources.
2. THE App SHALL display each Support_Resource with a name, short description (maximum 200 characters), contact information, and a link to the organization's website where available.
3. THE App SHALL organize Support_Resources into categories such as Legal Aid, Counseling, Shelter, and Helplines.
4. WHEN the Reporter taps a contact link for a Support_Resource, THE App SHALL open the appropriate communication channel (phone dialer, email client, or external website) using the device's native capability.

---

### Requirement 6: Panic Button

**User Story:** As a Reporter, I want a panic button always visible on screen, so that I can quickly reach emergency contacts if I feel unsafe.

#### Acceptance Criteria

1. THE App SHALL display the Panic_Button persistently on every page of the App.
2. WHEN the Reporter activates the Panic_Button, THE App SHALL immediately navigate to the Emergency Help section and display all Emergency_Contacts.
3. THE Panic_Button SHALL be visually distinguishable from other controls and reachable with a single tap.
4. THE App SHALL render the Panic_Button in a position that does not obscure primary content on mobile viewports.

---

### Requirement 7: Quick Exit Button

**User Story:** As a Reporter, I want a quick exit button, so that I can instantly hide the App if someone approaches and I feel unsafe.

#### Acceptance Criteria

1. THE App SHALL display the Quick_Exit_Button persistently on every page of the App.
2. WHEN the Reporter activates the Quick_Exit_Button, THE App SHALL navigate the browser to a neutral, non-identifying external page (e.g., a weather or news site) within 500 milliseconds.
3. THE Quick_Exit_Button SHALL be visually distinguishable and reachable with a single tap without requiring confirmation.
4. THE App SHALL position the Quick_Exit_Button so that it is accessible on mobile viewports without scrolling.

---

### Requirement 8: Admin Dashboard

**User Story:** As an Admin, I want to view, filter, and export submitted reports, so that I can analyze incident trends and coordinate responses.

#### Acceptance Criteria

1. THE App SHALL provide an Admin Dashboard accessible only to authenticated Admins via a secure login mechanism.
2. THE Admin Dashboard SHALL display a paginated list of all Reports showing harassment type, date/time, location (if provided), and submission timestamp.
3. WHEN an Admin applies a filter by harassment type, THE Admin Dashboard SHALL display only Reports matching the selected type within 2 seconds.
4. WHEN an Admin applies a filter by date range, THE Admin Dashboard SHALL display only Reports submitted within the specified range within 2 seconds.
5. WHEN an Admin requests a CSV export, THE Admin Dashboard SHALL generate and download a CSV file containing all currently filtered Reports within 5 seconds.
6. THE Admin Dashboard SHALL NOT display any PII in Report records, consistent with the anonymity guarantee in Requirement 1.
7. THE App SHALL enforce that unauthenticated requests to Admin Dashboard routes receive a 401 or 403 HTTP response.

---

### Requirement 9: Privacy and Security

**User Story:** As a Reporter, I want to know my data is handled securely and privately, so that I can trust the App with sensitive information.

#### Acceptance Criteria

1. THE App SHALL transmit all data between the client and server over HTTPS.
2. THE App SHALL display a Privacy Policy page that describes what data is collected, how it is stored, and how long it is retained, accessible from every page via a footer link.
3. THE App SHALL NOT set tracking cookies or load third-party analytics scripts that identify individual users.
4. THE App SHALL store Evidence_Upload files in a location that is not publicly accessible without authorization.
5. IF a Reporter navigates away from the report form without submitting, THEN THE App SHALL NOT persist any partially entered form data to the server.

---

### Requirement 10: Mobile-First Responsive Design

**User Story:** As a Reporter using a mobile device, I want the App to be easy to use on a small screen, so that I can report incidents quickly from anywhere.

#### Acceptance Criteria

1. THE App SHALL render correctly and be fully functional on viewport widths from 320px to 2560px.
2. THE App SHALL use a calming color palette based on blue and purple tones throughout the interface.
3. THE App SHALL organize primary navigation into three tabs: Report, Help, and Resources.
4. THE App SHALL meet WCAG 2.1 AA color contrast requirements for all text and interactive elements.
5. THE App SHALL use touch-friendly tap targets with a minimum size of 44×44 CSS pixels for all interactive controls.

---

### Requirement 11: Multilingual Support (Optional)

**User Story:** As a Reporter who prefers Kannada, I want to use the App in my language, so that I can understand and complete the report form comfortably.

#### Acceptance Criteria

1. WHERE multilingual support is enabled, THE App SHALL support at least two Locales: English (en) and Kannada (kn).
2. WHERE multilingual support is enabled, THE App SHALL provide a language selector control accessible from every page.
3. WHEN the Reporter selects a Locale, THE App SHALL re-render all UI text in the selected Locale within 1 second without reloading the page.
4. WHERE multilingual support is enabled, THE App SHALL persist the Reporter's Locale preference for the duration of the browser session.

---

### Requirement 12: AI Chatbot Guidance (Optional)

**User Story:** As a Reporter who is unsure how to describe an incident, I want an AI chatbot to guide me, so that I can complete the report form with confidence.

#### Acceptance Criteria

1. WHERE the Chatbot is enabled, THE App SHALL display a Chatbot control accessible from the report form.
2. WHEN the Reporter opens the Chatbot, THE Chatbot SHALL greet the Reporter and offer to help complete the report form.
3. WHEN the Reporter provides a description of an incident in natural language, THE Chatbot SHALL suggest appropriate values for the harassment type and description fields.
4. WHERE the Chatbot is enabled, THE App SHALL NOT transmit any Reporter-provided text to third-party services without displaying a disclosure notice.
5. IF the Chatbot service is unavailable, THEN THE App SHALL hide the Chatbot control and allow the Reporter to complete the form without it.

---

### Requirement 13: Map View of Nearby Help Centers (Optional)

**User Story:** As a Reporter, I want to see a map of nearby help centers, so that I can find in-person support close to my location.

#### Acceptance Criteria

1. WHERE the map feature is enabled, THE App SHALL display an interactive map on the Support Resources page showing the locations of nearby Support_Resources.
2. WHEN the Reporter grants location permission, THE App SHALL center the map on the Reporter's detected location and display Support_Resource markers within a 50 km radius.
3. WHEN the Reporter taps a Support_Resource marker, THE App SHALL display the name, description, and contact information for that Support_Resource.
4. IF the Reporter denies location permission, THEN THE App SHALL display the map centered on a default regional location without exposing the Reporter's coordinates.
5. WHERE the map feature is enabled, THE App SHALL NOT transmit the Reporter's coordinates to the map tile provider in a way that links coordinates to a specific session or identity.
