# Quizly Frontend

![Quizzy Logo](assets/icons/logoheader.png)

## 📌 Projektübersicht

**Quizly** ist eine interaktive Quiz-Applikation, mit der Nutzer eigene Quizzes erstellen, spielen und verwalten können. Das Interface besticht durch ein modernes Design im Dark-Theme mit dynamischen grünen Akzenten, um eine intuitive und ansprechende User Experience zu bieten.

Dieses Projekt wurde von **Amas Movsisian** im Rahmen eines Lernprojekts der **Developer Akademie** entwickelt. Es dient der Vertiefung von fortgeschrittenen Frontend-Konzepten, API-Anbindungen und sicheren Authentifizierungs-Workflows.

---

## ✨ Features

* **Sichere Authentifizierung:** Kompletter Flow für Registrierung, Login und Logout.
* **KI-gestützte Quiz-Generierung:** Erstellung von individuellen Quizzes direkt über YouTube-URLs.
* **Interaktiver Quiz-Modus:** Anspruchsvolles UI für Multiple-Choice-Fragen mit direkter Auswertung.
* **Ergebnis-Analyse:** Detaillierte Übersicht der Quiz-Ergebnisse inklusive Anzeige von korrekten und falschen Antworten.
* **Quiz-Bibliothek (CRUD):** Übersichtliche Verwaltung, Bearbeitung und Löschung der eigenen Quizzes.

---

## 🔒 Technische Anforderungen & Security

Das Frontend kommuniziert mit einem Backend, welches strikte Sicherheitsstandards erfüllt:

* **JWT & HttpOnly Cookies:** Die Authentifizierung erfolgt über JSON Web Tokens. Aus Sicherheitsgründen wird der Access-Token als `HttpOnly`-Cookie gesetzt. 
* **Frontend-Security:** Das Frontend hat *keinen* direkten Zugriff auf den Token (kein Auslesen via `localStorage` oder manuelle `Authorization`-Header), was Schutz vor XSS-Angriffen bietet.
* **CORS-Konfiguration:** Anfragen an geschützte Routen setzen voraus, dass das Backend CORS-Anfragen für die lokale Frontend-Domain korrekt erlaubt (`credentials: true`).

---

## 📂 Projektstruktur

Das Projekt ist modular und sauber strukturiert, um eine einfache Skalierbarkeit zu gewährleisten:

```text
Quizzy_frontend/
├── assets/               # Statische Ressourcen
│   ├── fonts/            # Schriftarten
│   ├── icons/            # Icons & Logos
│   └── img/              # Bilder
├── pages/                # HTML-Seiten der Applikation
│   ├── legalnotice.html  # Impressum
│   ├── library.html      # Quiz-Bibliothek (Übersicht)
│   ├── login.html        # Login-Maske
│   ├── privacy.html      # Datenschutzrichtlinie
│   ├── quiz.html         # Der aktive Quiz-Bildschirm
│   ├── quizoverview.html # Detailansicht / Vorschau eines Quizzes
│   └── registration.html # Registrierungs-Maske
├── shared/               # Wiederverwendbare Module
│   ├── css/              # Modulare Stylesheets
│   │   ├── auth.css      # Login/Registrierung Styles
│   │   ├── fonts.css     # Font-Einbindungen
│   │   ├── library.css   # Bibliotheks-Styles
│   │   ├── policy.css    # Rechtliche Seiten Styles
│   │   ├── quiz.css      # Quiz-Interface Styles
│   │   ├── quizoverview.css
│   │   ├── standart.css  # Basis-Layout & Resets
│   │   ├── toastmsg.css  # Benachrichtigungs-Popups
│   │   └── variables.css # Globale CSS-Variablen (Farben, Abstände)
│   └── js/               # JavaScript-Logik
│       ├── api.js        # Zentrale API-Schnittstelle (fetch-Abfragen)
│       ├── auth.js       # Login-/Logout-Logik
│       ├── config.js     # Globale Konfigurationsvariablen (z.B. API-URL)
│       ├── header.js     # Dynamische Header-Komponente
│       ├── helper.js     # Nützliche Hilfsfunktionen
│       ├── library.js    # Logik für die Quiz-Verwaltung
│       ├── quiz.js       # Ablaufsteuerung des Quizzes
│       ├── quizoverview.js
│       └── template.js   # Wiederverwendbare HTML-Templates
├── index.html            # Haupteinstiegspunkt (Landing Page)
└── styles.css            # Globale Styles