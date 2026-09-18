# Betriebsanleitung: MwSt-Rechner

**Engine:** `mwst-rechner.html` · **Stand:** 2026-09 · **Version:** 5

Single-File-HTML-Rechner für deutsche Umsatzsteuer-Voranmeldungen:
Netto/Brutto, Ausgangs- und Eingangsrechnungen, Zahllast, ELSTER-Kennzahlen.
Rechnung ausschließlich mit Ganzzahl-/Brucharithmetik (`BigInt`), kaufmännische
Rundung nach DIN 1333, Autosave im Browser.

---

## 1. Zweck und Abgrenzung

Übliche Web-Rechner arbeiten mit JavaScript-Fließkommazahlen
(`(1.005).toFixed(2)` ergibt `1.00` statt `1.01`). Das führt zu
Cent-Differenzen auf Rechnungen und Abweichungen in der UStVA. Dieser Rechner
vermeidet das durch durchgehende Ganzzahlrechnung. Er kann:

- Netto ↔ Brutto umrechnen (Mischsteuersätze, Gutschriften), Cent-genau
- Vorsteuer aus Bruttobelegen ermitteln (§ 15 UStG) und die Zahllast ausweisen
- Beträge auf ELSTER-Voranmeldungs-Kennziffern mappen, inkl. Euro-Rundung nach § 46 Abs. 1 AO

Er kann **nicht**: Buchungsstapel erzeugen, Belege auf die Pflichtangaben nach
§ 14 Abs. 4 UStG prüfen oder Steuerberatung ersetzen. Für Sonderfälle
(Differenzbesteuerung, Reverse-Charge § 13b UStG, innergemeinschaftliche
Dreiecksgeschäfte) ist eine Steuerberatung zuständig.

---

## 2. Voraussetzungen und Start

| | |
|---|---|
| **Installation** | Keine. Eine HTML-Datei (~30 kB), per Doppelklick öffnen. |
| **Internet** | Nicht erforderlich; läuft offline (`file://`), auch vom USB-Stick. |
| **Datenhaltung** | ausschließlich `localStorage` des Browsers, kein Datenversand |
| **Browser** | Jeder mit ES2020 (BigInt): aktuelle Chrome, Firefox, Safari, Edge |
| **Mobil** | responsive; Eingabefelder öffnen das Ziffern-Keyboard (`decimal`) |

Der Arbeitsstand wird fortlaufend automatisch gespeichert und nach dem
Schließen des Tabs wiederhergestellt. „Feld leeren“ setzt alles zurück.
Hinweis: Im privaten/Inkognito-Fenster wird `localStorage` beim Schließen gelöscht.

---

## 3. Module

```
1. Einstellungen          Kleinunternehmer-Option, Netto/Brutto, Rundungspfad
2. Ausgangsrechnungen     Positionen, Live-MwSt, Korrekturen
3. Eingangsrechnungen     Vorsteuer aus Bruttobelegen
4. Ergebnis               Zahllast, ELSTER-Kz, Summenkontrolle
5. Schnell umrechnen      Netto ↔ Brutto in beide Richtungen
```

### 3.1 Einstellungen
- **Kleinunternehmer (§ 19 UStG):** schaltet den USt-Ausweis ab und sperrt
  gleichzeitig den Vorsteuerabzug (§ 19 Abs. 2 UStG).
- **Eingaberichtung:** standardmäßig Netto; umschaltbar auf Brutto
  (z. B. für B2C-Geschäfte und Quittungen).
- **Rundungspfad:** wahlweise Einzelfall-Rundung (Positions-rund plus
  Summenkontrolle, DATEV-Üblich) oder Gesamtsummen-Rundung (je Steuersatz erst
  summieren, dann runden).

### 3.2 Positionen (Ausgangsrechnungen)
- **Formate:** `1.234,56`, `1234.56`, mit Leerzeichen oder `€` werden akzeptiert.
- **Steuersätze:** 19 %, 7 %, 0 %, historische Sätze (16 %, 3 %) oder freier Satz.
- **Negative Beträge** gelten als Gutschriften/Stornos und mindern Steuer- und
  Gesamtsummen; die Rundungskontrolle bleibt erhalten.
- Im Brutto-Eingabemodus zeigt die fünfte Spalte das rechnerische Netto
  (Bemessungsgrundlage); Überschriften und Summenzeile passen sich an.

### 3.3 Vorsteuer (Eingangsrechnungen)
Belege werden immer brutto erfasst. Die Vorsteuer wird exakt über den Faktor
`s / (100 + s)` berechnet (z. B. 19/119, 7/107) — ohne Zwischenrundung.

### 3.4 Ergebnis
- **Zahllast** = Umsatzsteuer − abziehbare Vorsteuer; bei negativem Wert wird
  auf „Erstattung/Überschuss“ umgestellt.
- **§ 46 Abs. 1 AO:** Beträge werden für die ELSTER-Übertragung auf volle Euro
  gerundet; bei Erstattungen betragsbezogen kaufmännisch
  (z. B. −1.668,66 € → −1.669 €).
- **Summenkontrolle:** ein Statusbalken prüft, ob die Summe der Einzelsteuern
  centgenau der Steuer aus der Summenbasis entspricht.

### 3.5 Schnell umrechnen
Zwei-Felder-Werkzeug: Eingabe ins Nettofeld berechnet das Brutto und umgekehrt.
Das fokussierte Feld behält die Eingabekontrolle (kein Überschreib-Loop).

---

## 4. Freie Steuersätze

1. Dropdown „Freier Satz …“ wählen.
2. In der Tabellenzelle erscheint ein Eingabefeld.
3. Satz eintragen, Genauigkeit bis 0,01 % (z. B. `2,5`, `1,05`, `16,5`).
4. Ungültige Eingaben (leer, ≤ 0, ≥ 100) werden rot markiert; gerechnet wird mit
   dem letzten gültigen Wert. Abschluss mit Enter oder Tab, Rückkehr zur
   Standardauswahl über „↩“.

Freie Sätze werden intern in Basispunkten (1 bp = 0,01 %) als exakte Brüche
geführt; `1,05 %` = 105/10.000. Damit bleibt die Rechnung driftfrei.

---

## 5. Rundungsregeln unter der Haube

| Problem herkömmlicher Tools | Dieses Tool |
|---|---|
| Binärdrift (`0.1 + 0.2 != 0.3`) | Jeder Cent liegt als `BigInt` vor, reine Ganzzahlrechnung |
| Banker's Rounding | Kaufmännische Rundung nach DIN 1333 (ab 0,005 auf) |
| Rundungskaskaden bei Brutto-Eingabe | Exakte Bruch-Rückrechnung: USt = Brutto × s/(100+s) (§ 10 Abs. 1 Satz 2 UStG i. V. m. § 35 UStDV), keine Zwischenrundungen |
| Differenz Positions- vs. Summensteuer | Hare-Niemeyer-Ausgleich über den größten Rest |

**Beispiel Restausgleich:** drei Positionen à 0,08 € zu 19 % ergeben einzeln
gerundet je 0,02 € Steuer (Summe 0,06 €); über die Summenbasis (0,24 €) wären es
exakt 0,05 €. Der Überhang von 0,01 € wird der Position mit dem geringsten
rechnerischen Anspruch abgezogen (sichtbar markiert), sodass die
Summenkontrolle aufgeht.

---

## 6. Kleinunternehmer-Option (§ 19 UStG)

Bei aktivierter Option:
- Umsatzsteuer auf 0,00 € gesetzt, Brutto = Netto.
- Eingegebene Vorsteuern werden als „nicht abzugsfähig (§ 19 Abs. 2 UStG)“
  markiert und nicht von der Zahllast abgezogen; sie bleiben Betriebsausgaben.
- Der Hinweis „Gemäß § 19 UStG wird keine Umsatzsteuer berechnet.“ wird
  eingeblendet. Die Schwellenwerte (25.000 € Vorjahresumsatz / 100.000 €
  laufendes Jahr) sind eigenverantwortlich zu prüfen.

---

## 7. Export

### 7.1 Autosave
Jede Eingabe wird in Echtzeit in `localStorage` gesichert
(Status: „● automatisch gespeichert HH:MM“). Nach Neustart des Tabs ist der
Arbeitsstand wieder da.

### 7.2 Volltext-Export (Zwischenablage)
„Volltext kopieren“ legt eine formatierte Zusammenfassung (Ausgangsrechnungen,
Vorsteuer, Zahllast, ELSTER-Kennziffern) in die Zwischenablage — für Steuerbüro
oder Akte. Da Browser die Clipboard-API unter `file://` sperren, gilt die
Reihenfolge: Clipboard-API → `execCommand('copy')` → Dialog mit markiertem Text
zum manuellen Kopieren. Die Erfolgsmeldung erscheint nur nach tatsächlichem
Kopieren.

### 7.3 CSV-Export
„CSV (Excel)“ erzeugt `mwst-export-JJJJ-MM-TT.csv`:
Semikolon-getrennt, UTF-8 mit BOM (richtige Umlaute in deutscher Excel-
Installation), inklusive Ausgangs-/Eingangspositionen, Summen- und UStVA-Zeilen.

---

## 8. ELSTER-Kennziffern

| Kennziffer | Bezeichnung | Quelle im Rechner |
|---|---|---|
| Kz 81 | Steuerpflichtige Umsätze 19 % | Summe Nettobasis aller 19 %-Posten (volle Euro) |
| Kz 86 | Steuerpflichtige Umsätze 7 % | Summe Nettobasis aller 7 %-Posten (volle Euro) |
| Kz 66 | Abziehbare Vorsteuer | Gesamte Vorsteuer (Kleinunternehmer: 0 €) |
| Kz 83 | Verbleibende Zahllast / Erstattung | Endergebnis |
| Kz 45 | Steuerfreie Umsätze (§ 19 UStG) | nur bei aktiver Kleinunternehmer-Option |

Die Zuordnung ist Referenz: Gesetzliche Kennziffern können sich bei
Vordruck-Aktualisierungen ändern; ein Abgleich mit dem ELSTER-Formular bleibt
erforderlich.

---

## 9. Problemsuche

| Problem | Ursache | Lösung |
|---|---|---|
| MwSt-Feld bleibt leer | nicht parsebarer Betrag | Format prüfen (`1234,56`, `1234.56`, `1.234,56 €`) |
| Steuersatz-Zelle rot | freier Satz leer, ≤ 0 oder ≥ 100 | Wert korrigieren; mit Tab oder „↩“ zurück |
| Vorsteuer fehlt im Ergebnis | Kleinunternehmer-Option aktiv | bei Regelbesteuerung Option deaktivieren |
| Summenkontrolle meldet Abweichung | Rundungs-Extremfall bei vielen Minimalbeträgen | betroffene Position um 0,01 € anpassen |
| Kopieren unter `file://` schlägt fehl | Clipboard-API im lokalen Dateimodus gesperrt | automatischer Fallback (`execCommand`, Kopier-Dialog) oder CSV-Export |
| Daten nach Browser-Neustart weg | Inkognito-Fenster | reguläres Fenster verwenden |

---

## 10. Bewusste Grenzen

- keine Sachkonten (SKR03/SKR04), kein Buchungsjournal
- keine Belegprüfung auf § 14 Abs. 4 UStG-Pflichtangaben
- keine Steuerberatung
