# Kreditrechner

Rechnet Ratenkredite durch: Rate, Laufzeit, Betrag oder Zinssatz, mit Sondertilgung, Vergleich zweier Angebote und Umschuldung – als einzelnes HTML-Dokument, ohne Server, ohne Tracking, ohne externe Abhängigkeiten.

**Live:** https://www.btm404.de/Kreditrechner/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Kredit** | Gesucht wird wahlweise Rate, Laufzeit, Kreditbetrag oder Zinssatz; Eingabe als Effektiv- oder Sollzins |
| **Extras** | Schlussrate, jährliche und einmalige Sondertilgung, Nebenkosten (mitfinanziert oder sofort bezahlt) samt Jahreszins einschließlich dieser Kosten |
| **Ergebnis** | Zinsen, Gesamtbetrag, Kreditende, Diagramm, Tilgungsplan je Jahr und je Monat |
| **Kürzer oder länger?** | Rate und Zinsen für kürzere und längere Laufzeiten nebeneinander |
| **Und wenn ich spare?** | Wie lange es dauert, den Betrag mit derselben Rate anzusparen |
| **Vergleich** | Zwei Angebote nach Jahreszins und Gesamtkosten |
| **Umschulden** | Weiterzahlen gegen neuen Kredit samt Vorfälligkeitsentschädigung; Zinssatz, bis zu dem es sich lohnt |

---

## Bedienung

Alle Werte rechnen sofort mit. „Durchschnitt einsetzen“ trägt den fest hinterlegten Bundesbank-Durchschnitt passend zur Laufzeit ein. „Drucken / als PDF“ öffnet den Druckdialog; „Teilen“ erzeugt einen Link mit den Eingaben hinter „#“ – dieser Teil wird nicht an einen Server übertragen.
Sämtliche Berechnungen laufen ausschließlich im Browser; Eingaben werden weder gespeichert noch übertragen.

---

## Annahmen & Grenzen

Unverbindliche Modellrechnung. Keine Finanz- oder Rechtsberatung, kein Kreditangebot, keine Vermittlung.
- Monatszins aus dem Effektivzins: i = (1 + p / 100)^(1/12) − 1; aus dem Sollzins: i = p / 1200.
- Rate: R = (K − S / (1 + i)^n) × i / (1 − (1 + i)^−n); S ist die Schlussrate. Beträge auf den Cent gerundet, die letzte Rate gleicht aus.
- Jahreszins aus Zahlungen: Grundgleichung der Anlage zu § 16 PAngV mit zwölf gleich langen Monaten, ohne Tagesgenauigkeit.
- Vorfälligkeitsentschädigung: Höchstwert nach § 502 Abs. 3 BGB (1 %, bei höchstens einem Jahr Restlaufzeit 0,5 %, nie mehr als die restlichen Zinsen).
- Nicht enthalten: Baufinanzierung mit Zinsbindung, wechselnde Zinssätze, Ratenpausen.
- Grenzen: Beträge bis 1.000.000 €, 1 bis 360 Raten, bei gesuchter Laufzeit bis 600 Monate.

---

## Quelle der Durchschnittszinsen

Deutsche Bundesbank, MFI-Zinsstatistik, Konsumentenkredite an private Haushalte, Neugeschäft, Oktober 2026 (Ausgabe vom 02.12.2026). Fest eingetragen, kein Online-Abruf.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Diagramm als Inline-SVG; vollständig offline lauffähig, keine Online-Abrufe.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar).
- `index.html` ist minifiziert.

---

## Schriften

- Saira Stencil One – © 2019 The Saira Stencil Project Authors, SIL Open Font License 1.1.
- Barlow Condensed – © 2017 The Barlow Project Authors, SIL Open Font License 1.1.

Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten – auch an Logo, Favicon, Grafiken, Texten und Gestaltung sowie an den Zeichen „btm404“ und „tangomike“; jede Verwendung, auch auszugsweise oder zum Training von Software, nur mit schriftlicher Genehmigung. Siehe [LICENSE](LICENSE).
Kontakt, Lob und Tadel: operator@btm404.de
[Übersicht & Datenschutz](https://www.btm404.de/)
