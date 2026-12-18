# MoersbergerIT (Marvin Mörsberger)

IT-Dienstleister und Softwareentwickler aus Sarstedt (Region Hannover). Ich entwickle deutschsprachige Web-Anwendungen für kleine Betriebe, Vermieter, Schulen und Privatpersonen sowie über 350 kostenlose Browser-Rechner und Datei-Werkzeuge unter [moersbergerit.de](https://www.moersbergerit.de/).

Alle Web-Apps laufen auf Servern in Deutschland. Offene Referenzdatensätze, Checklisten und kleinere Hilfsmodule veröffentliche ich hier unter MIT oder CC BY 4.0.

## Open Source & offene Daten

| Repository | Inhalt | Pakete / Spiegel | Lizenz |
|---|---|---|---|
| [`moersberger-open-data`](https://github.com/moersberger-cmd/moersberger-open-data) | 35 maschinenlesbare CSV-Referenzdatensätze für Deutschland und die EU (SV-Rechengrößen, BetrKV, ArbZG, ISO 2768-1 CNC, KMK-Noten, Grunderwerbsteuer, DIN/VOB, HACCP, E-Rechnung, SPF/DKIM/DMARC u. a.) | [Zenodo](https://doi.org/10.5281/zenodo.25341210) · [Harvard Dataverse](https://dataverse.harvard.edu/dataverse/moersbergerit) · [Hugging Face](https://huggingface.co/moersbergerit) · [Kaggle](https://www.kaggle.com/moersbergerit) | CC BY 4.0 |
| [`moersbergersport-open-data`](https://github.com/moersberger-cmd/moersbergersport-open-data) | 8 Sport-Referenzdatensätze (Hookless-Reifen, WA-Laufschuhe, DTU-Neopren, World Aquatics, IPF/DOTS/Wilks, HYROX, Windchill, Klettergrade) | [Zenodo](https://doi.org/10.5281/zenodo.25334971) · [Hugging Face](https://huggingface.co/datasets/moersbergerit/moersbergersport-open-data) · [Kaggle](https://www.kaggle.com/datasets/moersbergerit/moersbergersport-open-sports-datasets-122026) | CC BY 4.0 |
| [`mailcheck-api-client`](https://github.com/moersberger-cmd/mailcheck-api-client) | OpenAPI-Spezifikation und Zero-Dependency-Clients (Python, JavaScript/ESM, PHP, curl) für die [MailCheck-API](https://mailcheck.moersbergerit.de/api.html) | [PyPI](https://pypi.org/project/mailcheck-api-client/) · [npm](https://www.npmjs.com/package/mailcheck-api-client) | MIT |
| [`arbzg-check`](https://github.com/moersberger-cmd/arbzg-check) | Python- und JavaScript-Prüfbibliothek für das deutsche Arbeitszeitgesetz (Höchstarbeitszeit § 3, Pausen § 4, Ruhezeit § 5, JArbSchG) | [PyPI](https://pypi.org/project/arbzg-check/) · [npm](https://www.npmjs.com/package/arbzg-check) | MIT |
| [`betrkv-catalog`](https://github.com/moersberger-cmd/betrkv-catalog) | Strukturierter § 2 BetrKV-Katalog (17 Kostenarten, Standard-Verteilerschlüssel, Prüfung auf nicht umlagefähige Posten nach § 1 Abs. 2 BetrKV) | [PyPI](https://pypi.org/project/betrkv-catalog/) · [npm](https://www.npmjs.com/package/betrkv-catalog) | MIT |
| [`fristen-rechner-de`](https://github.com/moersberger-cmd/fristen-rechner-de) | Fristen- und Leistungsrechner (Python & JS): Kündigungsfristen (BGB/TKG), Widerspruchsfristen (4-Tage-Postzugang ab 2025) & SGB XI Pflegeleistungen | [PyPI](https://pypi.org/project/fristen-rechner-de/) · [npm](https://www.npmjs.com/package/fristen-rechner-de) | MIT |
| [`betrieb-gastro-utils`](https://github.com/moersberger-cmd/betrieb-gastro-utils) | Praxis-Helfer (Python & JS): HACCP-Temperaturprüfung (DIN 10508), Getränke-Inventur/Schwund, Gutschein-Verjährung (§ 195 BGB), Stempelkarte & faire Gruppen | [PyPI](https://pypi.org/project/betrieb-gastro-utils/) · [npm](https://www.npmjs.com/package/betrieb-gastro-utils) | MIT |
| [`handwerk-planung-de`](https://github.com/moersberger-cmd/handwerk-planung-de) | Planungs-Helfer (Python & JS): EU-Vergabeschwellenwerte 2026/2027, CNC-Kapazität/Liefertermin, Huf-Intervall, § 23 EStG, Mieteingangs-Abgleich & Bemusterungs-Vorlagen | [PyPI](https://pypi.org/project/handwerk-planung-de/) · [npm](https://www.npmjs.com/package/handwerk-planung-de) | MIT |
| [`email-security-utils`](https://github.com/moersberger-cmd/email-security-utils) | SPF- & DMARC-DNS-Parser (RFC 7208/7489, 10-Lookup-Prüfung) plus AES-256-GCM Referenz für URL-Fragment-verschlüsselte Einmal-Notizen | [PyPI](https://pypi.org/project/email-security-utils/) · [npm](https://www.npmjs.com/package/email-security-utils) | MIT |
| [`vob-bau-checklisten`](https://github.com/moersberger-cmd/vob-bau-checklisten) | Offene Prüf- und Übergabe-Checklisten vor Verdeckung im Handwerk (SHK-Dichtheit, DIN VDE 0100-600, DIN 18534 Abdichtung, CM-Belegreife, Brandschutz) | [PyPI](https://pypi.org/project/vob-bau-checklisten/) · [Zenodo](https://doi.org/10.5281/zenodo.25373061) · [Hugging Face](https://huggingface.co/datasets/moersbergerit/vob-bau-checklisten-de) · [Dataverse](https://doi.org/10.7910/DVN/F9RP4Y) | CC BY 4.0 |
| [`print-preflight-check`](https://github.com/moersberger-cmd/print-preflight-check) | Zero-Dependency-Prüfmodul (Python & JS) für Druckdaten-Kennwerte: effektive DPI, Beschnittzugabe, RGB-Hinweis und Datei-SHA-256 | [PyPI](https://pypi.org/project/print-preflight-check/) · [GitHub `v1.0.0`](https://github.com/moersberger-cmd/print-preflight-check/releases/tag/v1.0.0) | MIT |
| [`iso-2768-cnc`](https://github.com/moersberger-cmd/iso-2768-cnc) | Zero-Dependency-Modul (Python & JS) für DIN ISO 2768-1 Allgemeintoleranzen (f/m/c/v), Maßprüfung und CNC-Loszeit-Rechner | [PyPI](https://pypi.org/project/iso-2768-cnc/) · [GitHub `v1.0.0`](https://github.com/moersberger-cmd/iso-2768-cnc/releases/tag/v1.0.0) | MIT |
| [`gespraechsfragen-de`](https://github.com/moersberger-cmd/gespraechsfragen-de) | Offener Datensatz (405 deutschsprachige Gesprächsfragen in 10 Kontexten) + Python/JS-Loader für [Näher](https://naeher.moersbergerit.de/) | [PyPI](https://pypi.org/project/gespraechsfragen-de/) · [Zenodo](https://doi.org/10.5281/zenodo.25373059) · [Hugging Face](https://huggingface.co/datasets/moersbergerit/naeher-gespraechsfragen-de) · [Dataverse](https://doi.org/10.7910/DVN/MPIUEX) | CC BY 4.0 |
| [`caddy-botblock`](https://github.com/moersberger-cmd/caddy-botblock) | Caddy-Snippet zum Blocken von Scrapern und Datacenter-IPs ohne Suchmaschinen-Crawler auszusperren | GitHub | MIT |
| [`upload-audit`](https://github.com/moersberger-cmd/upload-audit) | DSGVO-konformer Python-Helper für zeitlich begrenzte Datei-Uploads mit automatischer Löschung | GitHub | MIT |
| [`cookiebot-adsense-npa`](https://github.com/moersberger-cmd/cookiebot-adsense-npa) | Vorlage für Cookiebot + Google Consent Mode v2 + nicht-personalisierte Anzeigen (NPA) | GitHub | MIT |

## Held-Apps (Web-Anwendungen)

### Handwerk, Bau & Produktion

| Anwendung | Zweck | Link |
|---|---|---|
| **Bauakte** | Baustellendokumentation vor Verdeckung: Verlegefotos, iPad-Skizzen, Prüfprotokolle mit Unterschrift und Übergabelink fürs Folgegewerk | [bauakte.moersbergerit.de](https://bauakte.moersbergerit.de/) |
| **AuswahlHeld** | Digitale Bemusterung und Sonderwunsch-Freigabe ohne Kundenkonto mit A4-Protokoll-PDF und Bestellliste | [auswahlheld.moersbergerit.de](https://auswahlheld.moersbergerit.de/) |
| **FreigabeHeld** | Druck- und Entwurfsfreigaben per Link (PDF, PNG, JPG, WebP) mit Pins, V1/V2-Vergleich, RGB-Hinweis und SHA-256-Protokoll | [freigabeheld.moersbergerit.de](https://freigabeheld.moersbergerit.de/) |
| **FertigungsHeld** | Kapazitätsplanung, Plantafel und Liefertermin-Prüfung für kleine CNC- und Metallwerkstätten | [fertigungsheld.moersbergerit.de](https://fertigungsheld.moersbergerit.de/) |
| **HufHeld** | Pferde- und Kundenverwaltung, Beschlagtermine, Tagestour und Rechnungen für Hufschmiede und Hufpfleger | [hufheld.moersbergerit.de](https://hufheld.moersbergerit.de/) |
| **Zuschlag** | Öffentliche Ausschreibungen für kleine Betriebe in Deutschland finden und vor Angebotsabgabe einschätzen | [zuschlag.moersbergerit.de](https://zuschlag.moersbergerit.de/) |

### Betrieb, Team & Gastronomie

| Anwendung | Zweck | Link |
|---|---|---|
| **DienstplanHeld** | Dienstplanung, Schichttausch und Arbeitszeitkonten für kleine Betriebe (ca. 3 bis 50 Mitarbeiter), ohne App-Pflicht | [dienstplanheld.moersbergerit.de](https://dienstplanheld.moersbergerit.de/) |
| **Urlaubsplaner** | Digitaler Urlaubsplaner mit Urlaubsanträgen, Resturlaub und Abwesenheitskalender für kleine Teams | [urlaubsplaner.moersbergerit.de](https://urlaubsplaner.moersbergerit.de/) |
| **NachweisHeld** | Reinigungsnachweise, HACCP-Temperaturlisten und Prüfbuch für Arbeitsmittel per QR-Code am Handy | [nachweisheld.moersbergerit.de](https://nachweisheld.moersbergerit.de/) |
| **ÜbergabeHeld** | Schlüssel-, Geräte- und Arbeitsmittel-Übergabe mit Unterschrift am Handy und PDF-Quittung | [uebergabeheld.moersbergerit.de](https://uebergabeheld.moersbergerit.de/) |
| **InventurHeld** | Getränke-Inventur für Gastronomie und Bars mit Abgleich gegen den Kassenbericht | [inventurheld.moersbergerit.de](https://inventurheld.moersbergerit.de/) |
| **TreueHeld** | Digitale Stempelkarte, Zehnerkarte, Wertgutschein, Warteschlange und Feedback-Aushang per QR-Code | [treueheld.moersbergerit.de](https://treueheld.moersbergerit.de/) |

### Immobilien & Vermietung

| Anwendung | Zweck | Link |
|---|---|---|
| **VermieterHeld** | Nebenkostenabrechnung nach BetrKV, Mieterhöhung, Anlage V und Kaution für private Vermieter | [vermieterheld.moersbergerit.de](https://vermieterheld.moersbergerit.de/) |
| **VerwalterHeld** | Laufende Mieteingänge, Rückstände, Mahnwesen und Betriebskosten für Privatvermieter (1 bis 50 Einheiten) und kleine Holdings | [verwalterheld.moersbergerit.de](https://verwalterheld.moersbergerit.de/) |
| **ImmoHeld** | Privater Haus- und Wohnungsverkauf ohne Makler mit Preisorientierung, Checklisten und Exposé-PDF | [immoheld.moersbergerit.de](https://immoheld.moersbergerit.de/) |

### Verträge, Bescheide & Ansprüche

| Anwendung | Zweck | Link |
|---|---|---|
| **VertragsHeld** | Private Verträge, Kündigungsfristen, Erinnerungen und Kündigungsschreiben verwalten | [vertragsheld.moersbergerit.de](https://vertragsheld.moersbergerit.de/) |
| **GewerbeHeld** | Geschäftsverträge, Abos, Leasing und Kündigungsfristen für kleine Unternehmen und Selbstständige | [gewerbeheld.moersbergerit.de](https://gewerbeheld.moersbergerit.de/) |
| **WiderspruchHeld** | Selbsthilfe bei Bescheiden (Pflege, Rente, Krankenkasse, Jobcenter): Klartext-Erklärung, Fristkontrolle und Widerspruchsentwurf | [widerspruchheld.moersbergerit.de](https://widerspruchheld.moersbergerit.de/) |
| **AnspruchHeld** | Erste Einschätzung und Antragsvorbereitung für Sozialleistungen in Deutschland (Wohngeld, Bürgergeld, Kinderzuschlag, Pflegegrad) | [anspruchheld.moersbergerit.de](https://anspruchheld.moersbergerit.de/) |
| **Pflegegeld-Rechner** | Pflegeleistungen nach SGB XI nach Pflegegrad und Leistungsart berechnen | [pflegegeld.moersbergerit.de](https://pflegegeld.moersbergerit.de/) |

### Schule & Alltag

| Anwendung | Zweck | Link |
|---|---|---|
| **TafelHeld** | Digitale Tafel für Lehrkräfte (Timer, Namensrad, Gruppen, Sitzplan, QR-Abstimmung) ohne Schüler-Konto | [tafelheld.moersbergerit.de](https://tafelheld.moersbergerit.de/) |
| **Näher** | Gespräche zu zweit: Beide beantworten dieselbe Frage über einen Einladungslink, sichtbar erst nach beiden Antworten | [naeher.moersbergerit.de](https://naeher.moersbergerit.de/) |

### E-Mail, Sicherheit & Werkzeug-Plattformen

| Projekt | Zweck | Link |
|---|---|---|
| **MailCheck** | Prüfung auf Wegwerf-E-Mail-Adressen und Alias-Dienste (95.000+ Domains, kostenlose JSON-API & OpenAPI) | [mailcheck.moersbergerit.de](https://mailcheck.moersbergerit.de/) |
| **DMARC-Checker** | Clientseitige Prüfung von SPF, DKIM und DMARC per DNS-over-HTTPS | [dmarc.moersbergerit.de](https://dmarc.moersbergerit.de/) |
| **SealedInbox** | Kostenlose temporäre E-Mail-Adressen (nur Empfang) und Ende-zu-Ende-verschlüsselte Einmal-Notizen | [sealedinbox.eu](https://sealedinbox.eu/) |
| **MoersbergerIT Tools** | Über 350 kostenlose Browser-Werkzeuge (E-Rechnung, SEPA, PDF schwärzen, Steuern, Haustechnik, Fristen) | [moersbergerit.de/tools.html](https://www.moersbergerit.de/tools.html) |
| **MoersbergerTools** | 93 kostenlose Browser-Werkzeuge für Büro, Finanzen & Alltag, [Offene Daten (CC BY 4.0)](https://www.moersbergertools.de/daten/) & [79 werbefreie Embeds](https://www.moersbergertools.de/einbinden/) | [moersbergertools.de](https://www.moersbergertools.de/) |
| **MoersbergerSport** | Reifendruck-, Übersetzungs-, Kurbellängen- und Lauf-Rechner auf Basis offener Rechenmodelle | [moersbergersport.de](https://www.moersbergersport.de/) |
| **MoersbergerGuide** | Unabhängige Parfum- & Duftzwilling-Vergleiche, [Preisindex (CC BY 4.0)](https://www.moersbergerguide.de/duftzwillinge/preisindex/) & [Flakon-Rechner](https://www.moersbergerguide.de/duftzwillinge/flakon-rechner/) | [moersbergerguide.de](https://www.moersbergerguide.de/) |

## Kontakt & Methodik

- Website: [www.moersbergerit.de](https://www.moersbergerit.de/)
- Methodik und Quellenprüfung: [moersbergerit.de/so-pruefen-wir/](https://www.moersbergerit.de/so-pruefen-wir/)
- Einbettbare Rechner & offene Daten: [moersbergerit.de/rechner-einbetten.html](https://www.moersbergerit.de/rechner-einbetten.html)
- E-Mail: `kontakt@moersbergerit.de`
