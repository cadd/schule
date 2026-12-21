# 📚 Lern-Welt für die 1. Klasse (Deutsch & Mathe)

Eine Sammlung interaktiver Lern-Apps (mit Ton / Sprachausgabe) und druckfertiger DIN-A4-Arbeitsblätter für Erstklässlerinnen und Erstklässler – komplett als statische HTML-Dateien ohne Build-Schritt.

🌐 **Live-Version:** https://lernwelt-klasse1-rk.web.app

---

## ✨ Enthaltene Übungen

### 📖 Deutsch
- **[Silben-Spaß](silben-spass.html)** *(Interaktiv · mit Ton)* – Laute spielerisch zusammenschleifen mit Silben-Rutsche, Gummi-Dehnen und Zweier-Training (nutzt die Audio-Dateien in `audio/`).
- **[Silben-Rutsche & Kärtchen](druckvorlagen.html)** *(A4-Druckvorlagen)* – Druckvorlagen mit Silben-Rutsche und Zwei-Buchstaben-Kärtchen (farbig oder farbsparend).
- **[Leseübung 11](leseuebung_11.html)** *(A4-Arbeitsblatt)* – Luftige Leseübung mit optionalen Silbenfarben (Blau/Rot) und wählbarem 1- oder 2-Seiten-Layout.
- **[Deutsch-Übungsset](deutsch_klasse1_hj1.html)** *(Interaktiv + 8 A4-Blätter)* – Laute hören (Anfang · Mitte · Ende), Silben schwingen, Wörter & Sätze lesen sowie Silben verbinden (`A E I O U · L M S T R N D F`) mit Vorlesefunktion, Lösungsansicht und Aufgabengenerator.
- **[Deutsch: Lesen, Artikel & Sätze](deutsch_lesen_schreiben.html)** *(Interaktiv + 6 A4-Blätter)* – Genau lesen (Minimalpaare), `der / die / das`, Suchbild („Ist alles da?“), Wörter zu Sätzen ordnen, Laute hören & lauttreu schreiben mit Silbenkönigen (`A E I O U`).

### 🔢 Mathematik
- **[Mathe-Übungsset](mathe_klasse1_hj1.html)** *(15 A4-Arbeitsblätter)* – Komplettes Übungsset für das 1. Halbjahr im Zahlenraum bis 10 (Mengen, Zerlegen, Plus/Minus, Formen, Zahlenhäuser & Zahlenstrahl).
- **[Mathe: Zahlenstrahl](mathe_zahlenstrahl.html)** *(Interaktiv + 4 A4-Blätter · bis 10 & 20)* – Zahlen finden, Frosch-Hüpfen sowie Plus & Minus am Zahlenstrahl.
- **[Mathe: Zahlenhäuser](mathe_zahlenhaeuser.html)** *(Interaktiv + 4 A4-Blätter · bis 10 & 20)* – Zahlen sicher zerlegen mit Punkte-Hilfe, Dachzahl-Profi & Wunsch-Haus.
- **[Zahlenhäuser mit Rechenstäben](mathe_rechenstaebe.html)** *(Animiert + 4 A4-Blätter · bis 10 & 20)* – Animierte farbige Rechenstäbe zeigen Schritt für Schritt, welcher Stab passt.
- **[Mathe: Plus-Rechenaufgaben](mathe_plus.html)** *(Interaktiv + 4 A4-Blätter · bis 10 & 20)* – Plus-Training mit Punktefeld, Lückenaufgaben, Tauschaufgaben & Blitz-Runde.
- **[Plus mit Rechenstäbchen](mathe_plus_rechenstaebe.html)** *(Animiert + 4 A4-Blätter · bis 10 & 20)* – Animierter Rechenweg mit farbigen Rechenstäbchen (inkl. Zehnerübergang „Erst bis zur 10!“).
- **[Rechengeschichten (Addieren)](mathe_rechengeschichten.html)** *(Interaktiv + 4 A4-Blätter · bis 10 & 20)* – Bildgeschichten erzählen und Plus-Aufgaben finden (Parkbank, Teich, Ast, Parkplatz u. v. m.) mit Vorlesefunktion.
- **[Zahlenhäuser mit Mengen & Grenze](mathe_zahlenhaeuser_mengen.html)** *(Interaktiv + 4 A4-Blätter · bis 10 & 20)* – Gesamtmenge auf jeder Etage visuell erfassen mit klarer Grenze zwischen gegebener und gesuchter Menge (inkl. Grenze selbst setzen).

---

## 🖨️ Druck-Funktionen

Alle Arbeitsblätter sind direkt für **DIN A4 (Hochformat)** optimiert und enthalten einen **18 mm Heftrand links** zum Lochen/Abheften. Viele Sets bieten zusätzlich:
- **🎲 Neue Aufgaben:** Erzeugt per Klick frische, zufällige Aufgaben.
- **✓ Lösungen:** Blendet Lösungen für Eltern/Lehrkräfte ein und aus.
- **🖨️ Farbsparend:** Druckfreundliche Schwarz-Weiß-Darstellung.
- **🔵🔴 Silbenfarben:** Optionale Hervorhebung der Silben in Blau und Rot (Deutsch).

---

## 🚀 Lokal starten

Da alle Seiten reines HTML, CSS und JavaScript sind, kann `index.html` direkt im Browser geöffnet werden – oder über einen einfachen lokalen Webserver (empfohlen für Audio-Wiedergabe):

```bash
npx serve .
```

## ☁️ Deployment (Firebase Hosting)

Das Projekt wird über Firebase Hosting (`lernwelt-klasse1-rk`) ausgeliefert:

```bash
npx -y firebase-tools@latest deploy --only hosting --project lernwelt-klasse1-rk
```
