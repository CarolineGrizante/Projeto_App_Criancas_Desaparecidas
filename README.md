<h1 align="center"> Support App for Missing Children Registration and Location (Prototype) </h1>

<p align="center">
  <strong>Academic Prototype</strong> of a mobile application designed to support the immediate search for missing children, featuring an interactive smartphone simulator built with HTML5, CSS3, and Vanilla JavaScript.
</p>

<p align="center">
  <a href="README.pt-BR.md">🇧🇷 Read in Portuguese</a>
</p>

> ⚠️ **PROJECT STATUS: PROTOTYPE / ACADEMIC SIMULATION**  
> This repository contains **exclusively a demonstrative front-end prototype**. All displayed data is **fictional**, there is no real backend or database, and **no real records should be created or shared** through this version.

---

## Team Members

- **Caroline da Silva Grizante** — ID: 114105
- **Emilly Emanuelly R. dos Santos** — ID: 114095
- **Marcela Lovatto** — ID: 113626

---

## About the Project

This prototype proposes a mobile application that connects family members, collaborating citizens, and authorized institutions in a responsible information network. The interface prioritizes rapid emergency communication, validation via Police Report (*Boletim de Ocorrência*), and forwarding tips to official channels.

It uses a **centered smartphone simulator** on the page, allowing evaluators and recruiters to navigate through every screen directly in the browser without installing a mobile app.

---

## Objectives

- Demonstrate the complete user flow of an immediate search application.
- Organize missing children's information in easy-to-read cards.
- Highlight official emergency channels, such as **190** (Police) and **181** (Anonymous Tip Line).
- Emphasize the importance of validation through a Police Report (*B.O.*).
- Simulate native device features such as GPS, camera, and sensors.
- Present a mobile-first interface with simple navigation and consistent visual design.

---

## Demonstrated Features

### 1. Home & Emergency
- Emergency alert advising users not to wait 24 hours.
- Quick access button to call **190**.
- Quick access to the **181** tip line.
- Shortcut to register a new case.
- Shortcut to search missing children.
- List of active alerts in the region.

### 2. Login & Authentication *(Simulated)*
- Login via email or CPF (Tax ID).
- Password field.
- "Remember this device" option.
- Terms of use and privacy policy acceptance.
- Link to account creation screen.

### 3. Account Creation *(Simulated)*
- Full name, CPF, phone number, and terms acceptance.
- Platform role selection:
  - Family Member
  - Collaborating Citizen
  - Institutional Representative

### 4. Missing Person Registration
Divided into didactic steps:
- Child's basic details and age.
- Last seen location.
- Physical characteristics and clothing worn.
- Police Report (*B.O.*) number and responsible police station.
- Simulated GPS pinning and photo upload.
- Image usage authorization.

### 5. Case List
Search simulated cases by name, city, neighborhood, or Police Report number. Each card shows:
- Child's initials, name, and age.
- City, neighborhood, and time/date of disappearance.
- Validated Police Report indicator.
- Link to full case details.

### 6. Case Details
Opens a panel displaying:
- Name, age, approximate location, and date of disappearance.
- Police Report number and reported characteristics.
- Last known location.
- Button to submit a tip and button to call the **181** tip line.

### 7. User Profile *(Simulated)*
- User info, email, phone number, and number of registered reports.
- Simulated permissions for location, camera, and notifications.
- Logout option.

### 8. Sensor Lab *(Simulated)*
- Accelerometer simulation with X, Y, and Z axes.
- Real-time updating values generated via JavaScript.
- Live motion chart rendered on HTML Canvas.
- Pause/resume button and didactic explanation about sensors.

---

## Visual Interface

- Centered smartphone frame with a simulated Dynamic Island.
- Dark navy-blue theme with **red** emergency accents and light beige pearlescent elements.
- Glassmorphism cards and mobile-inspired bottom navigation bar.
- Dark/light theme toggle and responsive layout.

---

## 🛠️ Technologies Used

- **Markup & Styling:** HTML5, CSS3 (Grid & Flexbox)
- **Logic:** Vanilla JavaScript (ES6+)
- **Graphics:** HTML Canvas (for the sensor chart)
- **Typography:** Google Fonts
- **Version Control:** Git & GitHub

> *No frameworks or servers (React, Vue, Angular, Node.js, or database) are required to run this prototype.*

---

## 📁 Project Structure

```text
criancas-desaparecidas/
│
├── index.html          # Main structure, smartphone simulator, screen selector & bottom nav
├── README.md           # Documentation (English)
├── README.pt-BR.md     # Documentation (Portuguese)
├── LEIA-ME.txt         # Quick local instructions
│
├── css/
│   └── styles.css      # Styling, themes, glassmorphism, animations & responsiveness
│
└── js/
    └── app.js          # Screen navigation, simulated auth/forms, filters, theme & sensor chart
```

---

## Current Limitations (Prototype Scope)

Because this is a front-end interface prototype:
- No database or real authentication.
- Does not send reports to authorities or validate Police Reports against official systems.
- Does not access real GPS, camera, or push notifications.
- Sensor chart values are artificially generated by JavaScript.
- Emergency links (190 and 181) depend on the user's device and browser.

---

## Future Improvements

- Build an API and database to store cases securely.
- Add role-based authentication and institutional dashboards.
- Integrate real maps, camera/image upload, and native mobile sensors.
- Implement encryption, audit logs, push notifications, and automated tests.
- Enhance accessibility and screen reader support.

---

## Security and Privacy Considerations

A production-ready application involving missing children must handle minors' personal data and images with extreme care. Before any real-world deployment, the following must be addressed:
- Compliance with data protection laws (**LGPD / GDPR**).
- Role-based access control, audit logs, and legal guardian consent.
- End-to-end encryption and secure image storage.
- Validation with competent authorities and protection against false reports.
- Data retention/deletion policies and strict non-exposure of exact public locations.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE) for educational, study, and presentation purposes. If used as a foundation for a real-world application, a full review of architecture, security, privacy, and legal requirements is mandatory before deployment.
