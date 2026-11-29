# Preisflieger Rechnung

Rechnungs-App für PC und Handy: Artikel per Nummer oder Name suchen, Rechnung oder Gutschrift als PDF erzeugen,
Zahlungs-QR-Code mit dem richtigen Betrag, an den Kunden per E-Mail/WhatsApp senden.

**Adresse:** https://preisflieger.github.io/Rechnungs_Vorlage_PREISFLIEGER/
(iPhone: in Safari öffnen → Teilen → „Zum Home-Bildschirm“ – danach immer nur über dieses Symbol öffnen.)

## Wie es zusammenhängt (seit 29.11.2026)
Alles läuft über den Shop **preisflieger.at** (Plugin „PREISFLIEGER Sync“) – kein OneDrive, kein Azure, keine Excel mehr:
- Artikel, Preise und Lagerstand kommen aus dem Shop.
- „Fertig & speichern“ legt das PDF im Shop ab (WordPress → WooCommerce → 🧾 Rechnungen (App)) und bucht die Mengen im Shop-Lager.
- Rechnungsnummern zählt der Shop für alle Geräte gemeinsam – keine doppelten Nummern.
- Kunden und Verlauf werden über den Shop zwischen PC und Handy abgeglichen.
- „Senden“ schickt einen „nur ansehen“-Link zum PDF im Shop.

## Einrichten (je Gerät einmal)
Zahnrad → **Shop (preisflieger.at)** → Zugang einfügen (steht in WordPress unter WooCommerce → PREISFLIEGER Sync → Rechnungs-App),
Haken setzen, „Verbindung testen“. Der Zugang ist geheim – nie weitergeben, nie auf GitHub.

## Aktualisieren
`index.html` und `sw.js` über **Add file → Upload files** ersetzen. Auf GitHub liegt nur die App selbst –
Kunden, Rechnungen und Verlauf liegen nie hier.
