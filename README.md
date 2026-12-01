# 🐍 PCEP Gehirn-Trainer Ultimate (300 Fragen Edition)

<div align="center">

[![🚀 HIER KLICKEN – LIVE WEB-APP IM BROWSER STARTEN](https://img.shields.io/badge/%F0%9F%9A%80%20HIER%20KLICKEN-LIVE%20WEB--APP%20IM%20BROWSER%20STARTEN-ffd23f?style=for-the-badge&logo=python&logoColor=black)](https://vuki73.github.io/pcep-gehirn-trainer/)

</div>

---

Ein unabhängiger Lerntrainer mit selbst erstellten englischen Übungs- und Fangfragen nach den Lernzielen der PCEP-Zertifizierung des Python Institute (OpenEDG). Keine Originalprüfungsfragen und keine offizielle Prüfungssoftware. Der Schwerpunkt liegt auf **PCEP-30-02**; der bestehende 30-03-Zusatzmodus bleibt optional.

## ✨ Features & Lern-Modi

* **300 Fragen insgesamt, 278 im Standardmodus PCEP-30-02.**
* **240 Single-Choice-, 25 Select-TWO-, 20 Code-Lücken- und 15 Code-Sortieraufgaben.**
* 28 längere Codefragen aus sieben parametrisierbaren Aufgabenfamilien mit 42 Parameterkombinationen.
* **157 markierte Fangfragen insgesamt (150 im 30-02-Modus).**
* Zwei eigenständige Erklärungsebenen: 👶 bildhafte Kohlenstoff-Erklärung und 🤓 fachliche Profi-Regel.
* Antwortbezogene Fehlerhinweise, 28 Fragen mit Trace Tables und mehrzeilige Musterlösungen für Sortieraufgaben.
* Deutsche Übersetzung, Ränge, Streaks, Fehler-Kiste und gespeicherter Lernfortschritt.
* Integrierter Spickzettel, Operator-Rangfolge, Exception-Stammbaum und englisch-deutsches Prüfungswörterbuch.

### Themen und Prüfungsgewichtung (PCEP-30-02)

| Block | Thema | Fragen pro Prüfung | Gewicht |
| --- | --- | ---: | ---: |
| 1 | Grundlagen und Operatoren | 7 | 18 % |
| 2 | Kontrollfluss und Schleifen | 8 | 29 % |
| 3 | Listen, Tupel, Dictionaries, Strings | 7 | 25 % |
| 4 | Funktionen und Exceptions | 8 | 28 % |
| Gesamt | | 30 | 100 % |

40 Minuten, Bestehensgrenze 70 %. Die Punkteberechnung ist eine **blockgewichtete Näherung** mit gleicher Bewertung innerhalb jedes Blocks, keine Rekonstruktion offizieller Einzelgewichte. Mehrfachauswahl und Sortierung werden vollständig richtig oder falsch gewertet. Der optionale 30-03-Zusatzmodus (35 Fragen, 50 Minuten) ist nicht als gleichwertig verifizierte Prüfungssimulation anzusehen.

Offizieller Lehrplan: [PCEP-30-02 Exam Syllabus](https://pythoninstitute.org/pcep-30-02-exam-syllabus).

## 🚀 Schnellstart

* **Aktuelle Web-App:** [Ultimate 300 starten](https://vuki73.github.io/pcep-gehirn-trainer/) oder die lokale `index.html` im Browser öffnen.
* `index.html` ist die maßgebliche Web-Version. `PCEP_Gehirn_Trainer_Ultimate.html` verweist aus Kompatibilitätsgründen auf diese Datei und enthält keine zweite Fragenbank mehr.
* **Legacy-Desktop (Tkinter, 200 Fragen):** `python pcep_quiz_app.py`. Dieser ältere Stand unterstützt die neuen Web-Fragetypen und die korrigierte Prüfungssimulation noch nicht vollständig. Für die aktuelle Prüfungsvorbereitung wird die Web-App empfohlen. Tkinter benötigt eine Python-Installation mit Tk-Unterstützung.

Die Web-App verwendet keine zusätzlichen JavaScript-Bibliotheken; Schriftarten werden über Google Fonts geladen. Lernfortschritte der Web-App und der alten Desktop-App sind getrennt gespeichert.

## ⌨️ Tastatur-Steuerung (Web)

| Taste | Aktion |
| :--- | :--- |
| **`1`–`4`** oder **`A`–`D`** | Antwort oder Fragment auswählen |
| **`Enter`** | Auswahl im Lernmodus prüfen / nächste Frage |
| **`Ü`** oder **`T`** | Deutsche Übersetzung ein-/ausblenden |
| **`←` / `→`** | In der Prüfungssimulation blättern |

Bei Sortieraufgaben und Code-Lücken sind Drag-and-Drop oder Klickauswahl möglich. Die echte beaufsichtigte Prüfung ist ohne unerlaubte Hilfsmittel abzulegen.

---

## 👨‍💻 Autor

Erstellt von **Vuk (`@Vuki73`)** im Rahmen des Software & AI Engineering Trainings.
