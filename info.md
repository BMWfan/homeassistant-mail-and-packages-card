# Mail and Packages Card

Eine moderne Sendungslisten-Karte für die [Mail and Packages](https://github.com/BMWfan/homeassistant-mail-and-packages-integration) Integration.

<img src="img/card-preview.png" alt="Kartenvorschau: Sendungsliste mit Zustellcode, Fahrerfoto und Briefvorschau" width="470" />

- **Sendungsliste** mit Paketdienst-Badge, Status, letztem Tracking-Ereignis, Ort und Zeit; Tippen öffnet die Sendungsverfolgung des Paketdienstes.
- **Zusammenfassung**: Pakete unterwegs, heute zugestellt, Briefe erwartet.
- **Amazon-Zustellcodes (OTP)** und **Amazon-Hub-Abholcodes** mit Ein-Tipp-Kopieren.
- **Fahrerfoto** bei zugestellten Sendungen.
- **Briefvorschau** mit Bildern pro Brief und Zustelldatum.
- Button „Jetzt prüfen", dunkles/helles Theme, Deutsch + Englisch.

## Keine Konfiguration nötig

Alle Entitäten werden automatisch aus der Entity-Registry erkannt (Plattform `mail_and_packages`):

```yaml
type: custom:mail-and-packages-card
```

## Installation

Follow the [HACS instructions](https://github.com/BMWfan/homeassistant-mail-and-packages-card#hacs) to install a compatible integration (version 0.6.0 or later) and add this repository as a **Dashboard**. A prerelease of the integration may be required.

For HACS, keep a single module at `/hacsfiles/homeassistant-mail-and-packages-card/Home-Assistant-Mail-And-Packages-Custom-Card.js`. For a manual installation only, use `/local/Home-Assistant-Mail-And-Packages-Custom-Card.js`. Reload the browser after updating.
