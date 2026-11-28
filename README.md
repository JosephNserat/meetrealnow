<p align="center">
  <img src="icon.png" width="120" alt="MeetRealNow App-Icon">
</p>

<h1 align="center">MeetRealNow</h1>

<p align="center">
  <b>Meet real people, in real life, in real time.</b><br>
  Standortbasierte Live-Dating-App für iOS – gebaut für spontane, echte Begegnungen statt endlosem Swipen.
</p>

<p align="center">
  🌐 <a href="https://meetrealnow.de">meetrealnow.de</a> &nbsp;·&nbsp; 📱 iOS (TestFlight, App-Store-Launch in Vorbereitung) &nbsp;·&nbsp; 📍 Start: München
</p>

---

## Die Idee

Dating-Apps führen oft zu wochenlangem Schreiben ohne Treffen. MeetRealNow dreht das um:
Die App zeigt auf einer Karte, **wer gerade in der Nähe offen für ein Kennenlernen ist**. Man schickt eine Anfrage, die andere Person entscheidet – und bei einem „Ja" trifft man sich direkt.

**Kernprinzipien**
- **Live statt Archiv:** Sichtbar ist nur, wer die App gerade aktiv nutzt.
- **Konsens vor Kontakt:** Kein Chat und kein Treffen ohne beiderseitige Zustimmung.
- **Kein Ghosting:** Anfragen werden beantwortet oder laufen nach 30 Minuten ab.
- **Reduzierte Profile:** Vorname, Foto, Intention – wer mehr wissen will, muss reden.

## Funktionen

| Bereich | Umsetzung |
|---|---|
| Live-Karte | Personen im wählbaren Umkreis (5 m bis 2 km), eigener Marker mit Profilbild |
| Anfragen & Matches | Anfrage → Annahme/Ablehnung → Match → Chat; Tageslimit serverseitig erzwungen |
| Verifizierung | 18+-Bestätigung, Selfie mit **automatischer Gesichtserkennung auf dem Gerät** |
| Sicherheit | Melden (mit E-Mail-Benachrichtigung an das Team), Blockieren in beide Richtungen, Sicherheitstipps |
| Privatsphäre | Modus „grob": Position wird **vor dem Upload** auf ein ~450-m-Raster gerundet; Unsichtbar-Schalter; Standort wird nach Inaktivität automatisch gelöscht |
| Konto | Registrierung mit E-Mail-Bestätigung, Passwort zurücksetzen, Konto vollständig in der App löschen |
| Rechtliches | Datenschutzerklärung, AGB und Impressum in App und Website |

## Architektur

```mermaid
flowchart LR
  App["📱 iOS-App<br/>React Native · Expo SDK 58"] -->|Auth, Datenbank, Storage| SB[("Supabase<br/>Postgres + Row Level Security")]
  App -->|Gesichtsprüfung im WebView<br/>MediaPipe, on-device| Web["🌐 meetrealnow.de<br/>Netlify"]
  SB -->|System-Mails| Resend["✉️ Resend<br/>(eigene Domain, DKIM/DMARC)"]
  SB -->|Trigger bei Meldung| Resend
  SB -->|pg_cron: veraltete Standorte löschen| SB
```

**Technik**
- **App:** React Native, Expo SDK 58, react-native-maps (Apple Karten), EAS Build & Submit
- **Backend:** Supabase (PostgreSQL, Auth, Storage), Zugriffsschutz vollständig über **Row Level Security**, `security definer`-Funktionen für Blockierungen und Tageslimits, `pg_cron` und `pg_net` für Hintergrundjobs und Benachrichtigungen
- **Gesichtserkennung:** Google MediaPipe Face Detector, selbst gehostet, läuft lokal im WebView – das Foto verlässt für die Prüfung nicht das Gerät
- **Website & Mail:** Netlify (HTTPS), eigene Domain, Resend (SMTP/API), ImprovMX (Support-Weiterleitung)

## Datenschutz & Sicherheit (Auszug)

- Genaue Position wird im Modus „grob" **nie übertragen** – die Rundung passiert auf dem Gerät.
- Blockierte Personen sehen sich gegenseitig nicht mehr; Anfragen und Nachrichten werden **von der Datenbank** abgelehnt, nicht nur in der App ausgeblendet.
- Wer die App schließt, verschwindet nach spätestens ~20 Minuten automatisch von der Karte.
- Selfies liegen in einem privaten Speicher, getrennt von öffentlichen Profilfotos.
- Kontolöschung entfernt Profil, Fotos, Selfie, Anfragen und Nachrichten vollständig.

## Meine Rolle

Gründer von MeetRealNow – verantwortlich für **Idee, Produktkonzept, UX, Umsetzung, Datenschutz-/Sicherheitskonzept und Go-to-Market**.
Die technische Umsetzung erfolgte **KI-gestützt** (u. a. mit Claude von Anthropic): Ich habe Anforderungen definiert, Architektur- und Sicherheitsentscheidungen getroffen, jede Funktion auf dem Gerät getestet und den kompletten Weg bis zur App-Store-Einreichung (Apple Developer Program, Domain, DNS, Mail-Infrastruktur, Rechtstexte) selbst gesteuert.

## Status

- ✅ Funktionsfähige iOS-App in TestFlight
- ✅ Website, Rechtstexte, Support-Adresse live
- 🔜 App-Store-Einreichung, Launch in München

---

<sub>Der Quellcode ist privat. Einblick auf Anfrage über <a href="https://meetrealnow.de/support/">meetrealnow.de/support</a>.</sub>
