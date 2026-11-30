🇩🇪 Deutsch | 🇬🇧 [English](SECURITY.md)

# Sicherheit

## Eine Lücke melden

Bitte **nicht als öffentliches Issue.** Nutzen Sie bei GitHub die private
Meldung: *Security → Report a vulnerability*. Die Funktion ist für dieses
Repository eingeschaltet; was Sie dort schreiben, sieht nur ich.

Dies ist eine Übungssammlung, kein Produkt mit Bereitschaftsdienst. Eine
Antwort kann ein paar Tage dauern. Ein Dankeschön gibt es trotzdem.

## Welche Stände gepflegt werden

Nur `main` und das jeweils neueste Release.

## Angriffsfläche

Sehr klein. Was hier entsteht, ist eine Klassenbibliothek mit Tests — kein
Dienst, kein Netz, keine Anmeldung, keine Daten. Die Übungen drehen sich um
`Equals` und `GetHashCode`, eine selbstgebaute `Dictionary` und verzögerte
Auswertung in LINQ. Nichts davon nimmt Eingaben von außen.

Bleiben zwei Dinge:

- **Was der Kurs lehrt.** Wenn eine Übung oder die Musterlösung eine unsichere
  Vorgehensweise als richtig darstellt, ist das eine echte Meldung. Wer eine
  Übungssammlung durcharbeitet, übernimmt ihre Gewohnheiten.
- **Die Lieferkette.** Die Tests ziehen xUnit und dessen Abhängigkeiten.
  Dependabot hält sie aktuell, die Sicherheitswarnungen sind eingeschaltet.

Dass eine Übung bewusst einen Fehler enthält, den man finden soll, ist
**keine** Lücke — das ist die Aufgabe.

## Was dafür getan ist

| Maßnahme | Wo |
|---|---|
| Bauen, Tests, Verweise und zweisprachige Dateipaare bei jedem Pull Request | `.github/workflows/ci.yml` |
| Dependabot wöchentlich, Sicherheitswarnungen, private Meldung | `.github/dependabot.yml`, Repository-Einstellungen |
