# Finale Präsentation – Time Track

## Kurze Darstellung der Zielsetzung / der avisierten Anwendung

**Time Track** ist eine digitale Zeiterfassung für Werkstudenten und Selbstständige, die ihre Arbeitszeiten unabhängig von betrieblichen Systemen dokumentieren möchten.

Kernziele:
- Arbeitszeiten erfassen, bearbeiten, löschen und exportieren
- Timer (Start/Pause/Stop) zur automatischen Aufzeichnung laufender Zeiten
- Zeiten Projekten zuordnen; Projekte in Organisationen gruppieren
- Anmeldung per **Passkey (WebAuthn/FIDO2)** – passwortlos und phishing-resistent
- Verfügbar auf allen Plattformen (Webanwendung, SPA)
- Barrierefreiheit nach WCAG 2.2 AA
- Deutsch und Englisch

Architekturziel: REST-JSON-API (Spring Boot) + Single-Page-Application (SolidJS), deploybar als einzelner Container.

---

## Beschreibung der fertiggestellten Anwendung

### Was wurde geschafft?

**Backend (Spring Boot 4.0.6, Java 25)**
- REST-API für alle Kernressourcen: `times`, `timer`, `projects`, `organizations`, `users`
- Authentifizierung via Username/Passwort + JWT-Cookie (httpOnly, SameSite=Strict)
- Organisationsverwaltung mit Rollen: OWNER, ADMINISTRATOR, MEMBER
- H2-In-Memory-Datenbank (für Demonstrationszwecke)
- Dockerfile + Devcontainer-Setup

**Frontend (SolidJS, TanStack Router/Query, Tailwind CSS v4, Material Design)**
- Zeitenliste, nach Kalenderwochen gruppiert, mit Inline-Bearbeitung und Löschen
- Infinite Scroll für Zeiten und Projekte
- Vollständiger Timer mit Start, Pause, Fortsetzen, Stoppen (inkl. Projektzuweisung per Dialog) und Verwerfen
- Projekt-CRUD
- Organisations-CRUD inkl. Mitgliederverwaltung (hinzufügen/entfernen, Rolle ändern)
- Einstellungen: Theme (System/Hell/Dunkel), Sprache (Deutsch/Englisch)
- Vollständige i18n via Mozilla Fluent (de-DE, en-US)
- Moderne Web-APIs: **Temporal API** (Polyfill), `Intl.DurationFormat`, `Intl.DateTimeFormat`, IntersectionObserver
- Invokers API (`commandfor`/`command`) für den Dialog zur Projektauswahl
- End-to-End-Tests mit Playwright (Auth, Zeiten, Timer, Projekte, Organisationen)
- `data-testid`-Attribute werden im Production-Build automatisch entfernt

### Was wurde nicht umgesetzt? Warum nicht?

| Geplantes Feature | Status | Grund |
|---|---|---|
| **Passkeys / WebAuthn** | Nicht umgesetzt | Implementierungskomplexität unterschätzt; WebAuthn erfordert eigene Challenge-Verwaltung, Authenticator-Metadaten-Datenbank und plattformspezifisches Browser-API-Handling. Stattdessen Username/Passwort + JWT. |
| **CSV-Export / Import** | Nicht umgesetzt | Zeitpriorisierung zugunsten stabilerer Kernfunktionen (Timer, Organisations-Rollen) |
| **Web Push Notifications** | Nicht umgesetzt | Erfordert separaten Push-Server und Service Worker; zu aufwändig für den Projektrahmen |
| **Skeleton Loading / Shimmer** | Nicht umgesetzt | UX-Verbesserung, die zeitlich zurückgestellt wurde |
| **PostgreSQL / SQLite** | H2 stattdessen | H2 reicht für Demonstrationszwecke; kein Persistent-Storage-Bedarf im Hochschulprojekt |
| **Horizontal Skalierung** | Nicht demonstriert | War von Anfang an als Non-Goal definiert |

---

## Vorführen der Anwendung

**Demo-Reihenfolge:**

1. **Registrierung** – Konto anlegen (`/sign-up`)
2. **Anmeldung** – Einloggen (`/sign-in`)
3. **Zeitenliste** – Übersicht nach Kalenderwochen, Total-Dauer je Woche
4. **Zeit erfassen** – Manuell Datum, Start- und Endzeit + Projekt eintragen (`/times/new`)
5. **Zeit bearbeiten / löschen** – Inline-Bearbeitung direkt in der Liste
6. **Timer** – Starten → Pausieren → Fortsetzen → Stoppen → Projekt auswählen → Zeit wird gespeichert
7. **Projekte** – Projekt erstellen, umbenennen, löschen
8. **Organisationen** – Organisation erstellen, Mitglied per Benutzername hinzufügen, Rolle ändern, Mitglied entfernen
9. **Einstellungen** – Theme wechseln (Hell/Dunkel/System), Sprache umschalten (DE ↔ EN)
10. **Abmelden**

---

## Lessons Learned und Resümee

**WebAuthn ist kein Drop-in-Feature.**  
Der ursprüngliche Plan, Passkeys als primäres Anmeldeverfahren zu verwenden, wurde unterschätzt. WebAuthn erfordert Attestation-/Assertion-Flows, eine Datenbank für Credentials und Challenges sowie sorgfältiges Handling von Transportmechanismen und Authenticator-Metadaten. Für ein Folge-Projekt wäre eine dedizierte Bibliothek (z. B. `webauthn4j` oder `spring-security-webauthn`) der richtige Einstieg.

**Die Temporal API ist produktionsreif (mit Polyfill).**  
Das Arbeiten mit `Temporal.Instant`, `Temporal.PlainDate` und `Temporal.PlainTime` statt dem alten `Date`-Objekt hat sich gelohnt. Zeitzonenkorrektheit und Duration-Berechnung sind deutlich weniger fehleranfällig. `Intl.DurationFormat` ist noch nicht überall nativ verfügbar, der Polyfill reichte aus.

**SolidJS + TanStack Query ist eine produktive Kombination.**  
Feingranulares Reaktivitätsmodell von SolidJS und das Query-Caching von TanStack Query ergänzen sich gut. Der Overhead für Optimistic Updates wäre beherrschbar gewesen, wurde aber zeitlich zurückgestellt.

**H2 als Entwicklungsdatenbank hat Einschränkungen.**  
Da die Datenbank bei jedem Neustart geleert wird, ist der Nutzen für Demonstrationszwecke begrenzt. SQLite wäre eine minimale Änderung für persistente Daten ohne separaten Datenbankserver.

**Scope-Management ist entscheidend.**  
Die Entscheidung, Passkeys nicht halb fertig abzuliefern und stattdessen Timer-Pause, Organisationsrollen und Playwright-Tests vollständig umzusetzen, hat zu einer kohärenteren Anwendung geführt. Ein bewusst begrenzter aber funktional dichter Umfang war die richtige Wahl.
