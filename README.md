<p align="center">
  <img src="assets/belegkiste/favicon.svg" width="100" height="100" alt="BelegKiste">
</p>

<h1 align="center">BelegKiste</h1>

<p align="center">
  <strong>Vom ersten Angebot bis zum letzten Zahlungseingang.</strong><br>
  Eine selbst gehostete Webanwendung für Selbstständige und kleine Unternehmen.<br>
  Kunden, Leistungen, Rechnungen und Belege bleiben im selben Vorgang zusammen.
</p>

<p align="center">
  <img alt="Entwicklungsstand Alpha" src="https://img.shields.io/badge/Status-Alpha-ffcd1c?style=flat-square">
  <img alt="Betrieb auf dem eigenen Server" src="https://img.shields.io/badge/Betrieb-Self--Hosting-174d91?style=flat-square">
  <img alt="E-Rechnung mit ZUGFeRD und XRechnung" src="https://img.shields.io/badge/E--Rechnung-ZUGFeRD%20%C2%B7%20XRechnung-174d91?style=flat-square">
  <a href="https://github.com/dbjspy/BelegKiste/blob/HEAD/LICENSE"><img alt="Lizenz Apache 2.0" src="https://img.shields.io/badge/Lizenz-Apache%202.0-174d91?style=flat-square"></a>
</p>

<p align="center">
  <a href="#funktionen">Funktionen</a> ·
  <a href="#vorgang">Vorgänge</a> ·
  <a href="#versand">Versand</a> ·
  <a href="#forderungen">Forderungen</a> ·
  <a href="#betrieb">Betrieb</a> ·
  <a href="#ausblick">Ausblick</a>
</p>

![Startseite mit offenen Rechnungen, Zahlungseingängen und ausstehendem Versand](assets/belegkiste/uebersicht.png)

<p align="center"><em>Ein Beispiel aus der Alpha mit Testdaten. Die Rechnung über 278,35 € ist offen. Der Versand steht noch aus.</em></p>

## Was steht heute an?

Eine Rechnung ist fertig. Hat der Kunde sie schon bekommen? Wie viel ist noch offen? Und welcher Schritt steht als Nächstes an? BelegKiste zeigt dir diese Informationen zusammen mit dem zugehörigen Auftrag. Von der Übersicht gelangst du direkt zum Beleg.

<a id="funktionen"></a>
## Funktionen auf einen Blick

| Bereich | Was du damit machen kannst |
| --- | --- |
| **Kunden & Leistungen** | Kontaktdaten pflegen, häufige Leistungen wiederverwenden und den bisherigen Schriftverkehr zuordnen. |
| **Angebote & Aufträge** | Kostenvoranschläge und Angebote getrennt erstellen, Änderungen festhalten und Nachträge zum Auftrag hinzufügen. |
| **Rechnungen** | Anzahlungen, Abschläge und Teilleistungen abrechnen, eine Schlussrechnung erstellen oder eine Rechnung korrigieren. |
| **Dokumente** | PDFs mit LaTeX erzeugen, E-Rechnungen vorbereiten und festgeschriebene Originale wiederfinden. |
| **Zahlungen** | Teilzahlungen erfassen, offene Beträge prüfen und bei Bedarf eine Quittung ausstellen. |
| **Ausgaben & EÜR** | Eingangsbelege erfassen, erkannte Daten prüfen und die Einnahmenüberschussrechnung als PDF oder Excel-Datei ausgeben. |
| **Zusammenarbeit** | Mehrere Mandanten verwalten und Aufgaben über Benutzerrollen verteilen. |

<a id="vorgang"></a>
## Ein Auftrag, alle zugehörigen Dokumente

Du hast 20 Bilder angeboten, der Kunde bestellt später fünf weitere. Im Vorgang kannst du die zusätzlichen Leistungen als Nachtrag festhalten. Beim Abrechnen siehst du, welche Leistungen zum Auftrag gehören und was bereits berechnet wurde.

Der Verlauf führt von der Rechnung über die Zahlung bis zum Abschluss. Ein Klick auf eine frühere Station bringt dich zurück zu den zugehörigen Unterlagen.

![Vorgang mit festgeschriebener Rechnung, offenem Versand und nächster Aktion](assets/belegkiste/vorgang.png)

<a id="versand"></a>
## Vor dem Versand beide Seiten prüfen

Links wählst du Empfänger und Versandweg. Rechts wechselst du zwischen der Nachricht und dem eigentlichen Dokument. So kannst du den Betrag, die Fälligkeit und den Anhang kontrollieren, bevor du die E-Mail abschickst.

Den Brief schon zur Post gebracht oder die Rechnung persönlich übergeben? Halte den Versandweg direkt am Dokument fest.

![Versandseite mit Auswahl des Versandwegs und Vorschau der E-Mail](assets/belegkiste/versand.png)

<details>
<summary><strong>Welche Rechnungsformate unterstützt BelegKiste?</strong></summary>

- **ZUGFeRD** verbindet eine lesbare PDF-Rechnung mit eingebetteten strukturierten Rechnungsdaten.
- **XRechnung** stellt die Rechnungsdaten als XML für die maschinelle Verarbeitung bereit.

Welche Ausgabe verfügbar ist, hängt vom Beleg und den eingerichteten Prüfwerkzeugen ab. Kontrolliere das gewünschte Format vor dem Versand.

</details>

<a id="forderungen"></a>
## Offen ist nicht automatisch überfällig

Im Beispiel sind noch **278,35 €** offen. Davon sind **0,00 €** überfällig. Die Rechnung steht in der Liste, aber eine Mahnung ist noch kein Thema.

Unter **Finanzen → Forderungen** kannst du offene Posten, Mahnstufen und die Übergabe an das Forderungsmanagement verfolgen. Über die verlinkte Nummer kommst du direkt zur Rechnung oder zum Vorgang.

![Forderungsübersicht mit offenen Posten, Fälligkeit und Link zum Vorgang](assets/belegkiste/forderungen.png)

## Belege erfassen und Zahlungen abgleichen

Du kannst Rechnungen und Kassenbons als Datei oder Foto erfassen. BelegKiste liest vorhandene strukturierte Daten, PDF-Text oder per OCR erkannten Text aus. Prüfe besonders Lieferant, Datum, Steuer und Betrag, bevor du die Ausgabe übernimmst.

Für den Zahlungsabgleich kannst du Transaktionsbelege hochladen. Eine direkte Bankanbindung ist dafür nicht erforderlich. Prüfe den tatsächlichen Zahlungseingang, bevor du eine Rechnung als bezahlt markierst.

> [!IMPORTANT]
> **BelegKiste ist in der Alpha.** Die abgebildeten Ansichten stammen aus einem lokalen Entwicklungsstand. Verwende zum Ausprobieren Testdaten. Prüfe insbesondere Ergebnisse der Belegerkennung und des Zahlungsabgleichs manuell.

<a id="betrieb"></a>
## Betrieb auf dem eigenen Server

BelegKiste besteht aus einer Browseroberfläche und einer Server-API. Für den Betrieb brauchst du den vollständigen Anwendungsquellstand. Die Dateien dieser GitHub-Vorschau allein reichen dafür nicht aus.

| Komponente | Technik |
| --- | --- |
| Oberfläche | JavaScript und Vite |
| Server | Node.js |
| Datenhaltung | PostgreSQL im Docker-Betrieb, alternativ SQLite |
| Belegdateien | Separater Dokumentenspeicher |
| PDF-Erzeugung | LaTeX |
| Texterkennung | Tesseract OCR |

<details>
<summary><strong>Lokaler Start mit vollständigem Quellstand</strong></summary>

Für eine neue Testinstallation benötigst du Node.js mit npm sowie Docker mit Compose. Öffne das Anwendungsverzeichnis mit <code>package.json</code> und <code>docker-compose.yml</code>.

```bash
npm ci
npm start
```

Öffne nach erfolgreichem Start [localhost:8080](http://localhost:8080). Für bestehende Installationen vor dem Start die bisherige Konfiguration bereitstellen. Bewahre die erzeugte <code>.env</code> vertraulich auf und veröffentliche sie nicht.

Zum Stoppen der Compose-Dienste im selben Verzeichnis:

```bash
docker compose stop
```

Plane für die Sicherung sowohl die Datenbank als auch den Dokumentenspeicher ein. Prüfe die Wiederherstellung mit einer getrennten Testinstallation.

</details>

<a id="ausblick"></a>
## Auf dem Weg zu Version 1.0

- Belegerkennung und Zahlungsabgleich mit schwierigen Vorlagen zuverlässiger machen.
- Datenschutzanfragen und Versandfreigaben direkt in die Arbeitsabläufe einbinden.
- Browserprüfungen, gleichzeitige Datenbankzugriffe und Wiederherstellung vor einer Veröffentlichung systematisch testen.

## Feedback

Wenn du einen Fehler beschreibst, helfen uns die betroffene Ansicht, die letzten Schritte, das erwartete Ergebnis und die verwendete Version. Nutze erfundene Beispieldaten. Entferne Namen, Adressen, Bankdaten und Zugangsdaten aus Screenshots.

<p align="center">
  <a href="https://github.com/dbjspy/BelegKiste/issues">Fehler melden oder Verbesserung vorschlagen</a> ·
  <a href="https://github.com/dbjspy/BelegKiste/blob/HEAD/LICENSE">Apache License 2.0</a>
</p>
