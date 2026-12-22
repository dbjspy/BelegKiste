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
  <img alt="Entwicklungsstand 0.7.0-alpha.1" src="https://img.shields.io/badge/Version-0.7.0--alpha.1-ffcd1c?style=flat-square">
  <img alt="Betrieb auf dem eigenen Server" src="https://img.shields.io/badge/Betrieb-Self--Hosting-174d91?style=flat-square">
  <img alt="DSGVO – Datenschutz integriert" src="https://img.shields.io/badge/DSGVO-Datenschutz%20integriert-174d91?style=flat-square">
  <img alt="E-Rechnung mit ZUGFeRD und XRechnung" src="https://img.shields.io/badge/E--Rechnung-ZUGFeRD%20%C2%B7%20XRechnung-174d91?style=flat-square">
  <a href="https://github.com/dbjspy/BelegKiste/blob/HEAD/LICENSE"><img alt="Lizenz Apache 2.0" src="https://img.shields.io/badge/Lizenz-Apache%202.0-174d91?style=flat-square"></a>
</p>

![Rechnung erstellen in BelegKiste – links die Leistungen für ein Fotoshooting, rechts die Live-Vorschau der Rechnung](assets/belegkiste/dokumentenerstellung.png)

<p align="center">
  <a href="#erstellen">Dokumente erstellen</a> ·
  <a href="#versand">Versenden</a> ·
  <a href="#vorgang">Vorgänge</a> ·
  <a href="#betrieb">Self-Hosting</a> ·
  <a href="#ausblick">Roadmap</a>
</p>

> **Alpha-Vorschau** · Die Screenshots zeigen Testdaten. Der vollständige Anwendungsquellcode ist in diesem Repository noch nicht verfügbar.

<a id="funktionen"></a>
<a id="erstellen"></a>
## Vom Angebot zur fertigen Rechnung

Du hast ein Fotoshooting mit 20 bearbeiteten Bildern angeboten. Später bestellt der Kunde fünf weitere. In BelegKiste hältst du die zusätzlichen Bilder als Nachtrag fest. Beim Abrechnen kannst du im selben Vorgang prüfen, was vereinbart war und welche Leistungen du schon berechnet hast.

### Welches Dokument brauchst du?

| Du möchtest … | Passende Dokumente |
| --- | --- |
| einen Preis nennen oder Kosten schätzen | Angebot, Kostenvoranschlag |
| einen Auftrag bestätigen oder ändern | Auftragsbestätigung, Nachtrag |
| vorab oder in Etappen abrechnen | Anzahlungsrechnung, Abschlagsrechnung, Teilrechnung |
| den Auftrag abrechnen | Rechnung, Schlussrechnung |
| eine Rechnung berichtigen | Rechnungskorrektur, Ergänzungsrechnung, Stornorechnung |
| eine Zahlung bestätigen | Quittung |

Die Schritte passen sich der Dokumentart an. Beim Angebot legst du etwa die Gültigkeit fest. Bei einer Rechnung bestimmst du, wann und wie der Kunde zahlen soll.

### So erstellst du eine Rechnung

| Schritt | Was du bearbeitest |
| :--- | :--- |
| **1 · Kunde** | Wähle den Empfänger und prüfe Rechnungsadresse, Dokumentnummer und Vorgangsbezug. |
| **2 · Leistungen** | Übernimm gespeicherte Leistungen oder ergänze eigene Positionen. Prüfe Mengen, Preise, Rabatte und die Gesamtsumme. |
| **3 · Zahlung** | Lege Zahlungsart, Zahlungsziel und Verwendungszweck fest. |
| **4 · Texte** | Passe Einleitung und Schlusstext an. Wähle Vorlage, Farbe und Sprache für dein Dokument. |
| **5 · Prüfen** | Kontrolliere die Angaben und das fertige Layout in der Vorschau, bevor du die Rechnung festschreibst. |

**Doch 25 statt 20 Bilder?** Klicke in der Schrittleiste direkt auf **Leistungen**, ändere die Menge und kehre zu **Prüfen** zurück. Die bereits eingegebenen Texte und Zahlungsangaben bleiben erhalten.

### PDF und E-Rechnung

BelegKiste erzeugt die PDF-Ansicht mit LaTeX. Für elektronische Rechnungen stehen je nach Beleg und eingerichteten Prüfwerkzeugen zwei Formate zur Verfügung.

- **ZUGFeRD** kombiniert die lesbare PDF-Rechnung mit eingebetteten Rechnungsdaten.
- **XRechnung** liefert die strukturierten Rechnungsdaten als XML-Datei.

<a id="versand"></a>
## Dokument versenden

Öffne **Dokument versenden** direkt am fertigen Beleg. Links bearbeitest du die Versandangaben. Rechts wechselst du zwischen **Nachricht** und **Dokument**, um Anschreiben und Anhang vor dem Versand zu vergleichen.

![Versand einer Rechnung mit den Schritten Empfänger, Nachricht und Prüfen und senden sowie der E-Mail-Vorschau](assets/belegkiste/versand.png)

1. **Empfänger wählen.** Prüfe die Zieladresse und wähle den Versandweg.
2. **Nachricht bearbeiten.** Passe Betreff und E-Mail-Text an und ergänze bei Bedarf weitere Anhänge.
3. **Prüfen und senden.** Vergleiche Empfänger, Rechnungsbetrag und Anhang. Ist alles richtig, wähle **E-Mail senden**.

**Per Post oder persönlich übergeben?** Halte die Übergabe direkt am Dokument fest. Bei E-Mails kannst du den Versandstatus im Postausgang nachsehen.

<a id="vorgang"></a>
## Beim nächsten Mal direkt weiterarbeiten

Im Vorgang findest du Angebot, Nachtrag und Rechnung zusammen. Im Beispiel ist die Rechnung bereits festgeschrieben. Der Versand steht noch aus. Über **Rechnung versenden** öffnest du die passende Versandseite.

![Vorgang mit festgeschriebener Rechnung und der nächsten Aktion Rechnung versenden](assets/belegkiste/vorgang.png)

<a id="forderungen"></a>
Nach dem Versand kannst du Zahlungen erfassen und bei Bedarf unter **Finanzen → Forderungen** offene Posten und Mahnstufen einsehen.

<a id="belege"></a>
<details>
<summary><strong>Weitere Funktionen für Belege und Buchhaltung</strong></summary>

- Eingangsrechnungen und Kassenbons als Foto oder Datei erfassen und erkannte Angaben prüfen.
- Transaktionsbelege ohne direkte Bankanbindung mit Rechnungen vergleichen.
- Die Einnahmenüberschussrechnung (EÜR) als PDF oder Excel-Datei ausgeben.

Belegerkennung und Zahlungsabgleich befinden sich in der Alpha. Kontrolliere die ausgelesenen Beträge und den tatsächlichen Zahlungseingang vor der Übernahme.

</details>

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
## Roadmap bis Version 1.0

Für Version 1.0 prüfen wir den gesamten Ablauf von der Dokumentenerstellung bis zum Versand. Dazu kommen die Einrichtung, Sicherung und Aktualisierung auf dem eigenen Server.

| Etappe | Was wir vorhaben |
| --- | --- |
| **0.7 · Alpha** – aktuell | Versionsanzeige und Änderungshistorie sind umgesetzt. Wir arbeiten an automatischen Prüfungen und zuverlässigem Speichern bei gleichzeitigen Änderungen. |
| **0.8 · Alpha** | Die Einrichtung Schritt für Schritt führen, die Systemverwaltung vom Arbeitsbereich trennen und Sicherung, Wiederherstellung und Updates zusammenführen. Ab 0.8.0 konzentrieren wir uns auf die Prüfung und Stabilisierung der Kernabläufe. |
| **0.9 · Geschlossene Beta** | Mit einem begrenzten Teilnehmerkreis vollständige Geschäftsvorgänge erproben, Rückmeldungen einarbeiten und mindestens 14 stabile Betriebstage in Folge dokumentieren. |
| **1.0 · Freigabekandidat** | Die konkrete Version erneut testen und die Ergebnisse der unabhängigen Sicherheits-, Datenschutz- und steuerlichen Prüfungen auswerten. |

Für **Version 1.0** gibt es noch keinen festen Termin. Voraussetzung sind bestandene Pflichtprüfungen, eine erfolgreiche Wiederherstellungsprobe, keine offenen schwerwiegenden Fehler und die ausdrückliche Freigabe durch die Projektleitung.

### Geplant für den eigenen Server

- **Systemverwaltung** – Betreiber sollen Systemzustand, Speicher, E-Mail-Versand und Sicherungen an einer Stelle prüfen können. Die Verwaltung des eigenen Mandanten bleibt im normalen Arbeitsbereich.
- **Updates über GitHub** – BelegKiste soll neue Versionen melden und die Änderungen anzeigen. Nach deiner Bestätigung soll die Installation die Herkunft des Updates prüfen, eine Sicherung anlegen und anschließend die Kernfunktionen testen.
- **Wiederherstellung** – Schlägt ein Update fehl, sollen Anwendung, Datenbank und Dokumente gemeinsam auf den letzten funktionierenden Stand zurückkehren.

<details>
<summary><strong>Ideen für die Zeit nach 1.0</strong></summary>

| Bereich | Geplante Erweiterungen |
| --- | --- |
| Kunden und Dokumente | Kundenportal, digitale Angebotsannahme, wiederkehrende Rechnungen, Lieferscheine und freie Anschreiben |
| Organisation | Zeiterfassung, Projekte, Kalender, Wiedervorlagen und Finanzprognosen |
| Buchhaltung | DATEV-Export, Steuerberaterzugang, Datenimport und mobile Belegerfassung |
| Bedienung | Globale Suche, Papierkorb für Entwürfe, Dark Mode und eigene Benachrichtigungsregeln |
| Integrationen | Öffentliche API, Erweiterungsmodule und optional eine direkte Bankanbindung |

Diese Ideen können sich mit den Rückmeldungen aus der Beta noch ändern.

</details>

## Geplante Module und ImmoKiste

**Vor Version 1.0** wollen wir die Modulverwaltung mit einem internen Testmodul erproben. Jeder Mandant soll selbst entscheiden können, welche freigegebenen Module er aktiviert. In der App-Auswahl siehst du nur Anwendungen, für die du berechtigt bist.

Über das Logo oben links sollst du zwischen Apps wechseln oder direkt eine häufig genutzte Aufgabe öffnen können. Wenn du oft wechselst, kannst du die App-Leiste links anheften. Der aktive Mandant und deine offenen Entwürfe sollen beim Wechsel erhalten bleiben.

### ImmoKiste · Immobilienverwaltung nach Version 1.0

Mit der geplanten **ImmoKiste** sollst du Immobilien und Wohneinheiten verwalten, Mietverträge zuordnen und Mieteingänge prüfen können. Die Übersicht zeigt im Entwurf, welche Wohnungen frei sind und wie viel Miete im laufenden Monat eingegangen ist. Für Dokumente und Versand soll ImmoKiste die vorhandenen Funktionen von BelegKiste nutzen.

| App-Auswahl mit Schnellzugriffen | ImmoKiste mit angehefteter App-Leiste |
| --- | --- |
| [![Entwurf der App-Auswahl am BelegKiste-Logo](assets/planung/app-wechsel.png)](assets/planung/app-wechsel.png) | [![Entwurf der ImmoKiste mit Vermietungsstand und Mieteingängen](assets/planung/immokiste.png)](assets/planung/immokiste.png) |

*Beide Bilder sind Konzeptentwürfe mit Beispieldaten. Die gezeigten Erweiterungen sind noch nicht verfügbar. ZeitKiste dient als Beispiel für eine weitere App.*

## Feedback

Wenn du einen Fehler beschreibst, helfen uns die betroffene Ansicht, die letzten Schritte, das erwartete Ergebnis und die verwendete Version. Nutze erfundene Beispieldaten. Entferne Namen, Adressen, Bankdaten und Zugangsdaten aus Screenshots.

<p align="center">
  <a href="https://github.com/dbjspy/BelegKiste/issues">Fehler melden oder Verbesserung vorschlagen</a> ·
  <a href="https://github.com/dbjspy/BelegKiste/blob/HEAD/LICENSE">Apache License 2.0</a>
</p>
