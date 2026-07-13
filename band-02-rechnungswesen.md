# GAM – Die Architektur einer modularen Unternehmenssoftware

> **Band 2 – Rechnungswesen**  
> Nachschlagewerk • Version 1.0

[← Band 1 – Geschichte und Architektur](band-01-geschichte-und-architektur.md) • Band 3 – Geräteverwaltung *(folgt)*

---

## Inhaltsverzeichnis

- [Einleitung](#einleitung)
- [1. Grundaufbau des Rechnungswesens](#1-grundaufbau-des-rechnungswesens)
- [2. Produkte und temporäre Produkte](#2-produkte-und-temporäre-produkte)
- [3. Dokumentarten](#3-dokumentarten)
- [4. Textsystem](#4-textsystem)
- [Zusammenfassung](#zusammenfassung)

---

# Einleitung

Das Rechnungswesen war eines der zentralen Module von **GAM**. Es entstand aus den Anforderungen des Praxisalltags und wurde im Laufe der Jahre um weitere Rechnungsarten, Textsysteme und Verwaltungsfunktionen erweitert.

Ziel dieses Bandes ist die fachliche Dokumentation der Konzepte hinter dem Rechnungsprogramm.

---

# 1. Grundaufbau des Rechnungswesens

## Historischer Hintergrund

Das Rechnungsprogramm wurde nach der ursprünglichen Geräteverwaltung entwickelt. Um bestehende Funktionen nicht zu verändern, entstanden eigene Tabellen wie `rechnungsgesellschaft`.

## Fachliches Konzept

Das Modul bildet den gesamten Lebenszyklus einer Rechnung ab – von der Leistungserfassung bis zur Ausgabe fertiger Dokumente.

## Datenmodell

| Bereich | Tabellen |
|---------|----------|
| Dokumentkopf | `rechnungsdetails` |
| Reguläre Positionen | `rechnung` |
| Temporäre Produkte | `rechnungsdummy` |
| Dokumentarten | `gutschrift`, `storno`, `zahlungsavis`, `p_*` |

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Neue Funktionen wurden ergänzt, ohne bestehende Tabellen umzubauen. So entstanden historisch gewachsene Doppelstrukturen, die den Produktivbetrieb nicht beeinträchtigten.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Das fachliche Modell ist weiterhin tragfähig. Künftig empfiehlt sich ein gemeinsames Dokumentmodell mit Dokumenttypen statt separater Positionstabellen.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Bewährte Workflows bleiben erhalten. Die Datenstruktur wird schrittweise vereinheitlicht.

---

# 2. Produkte und temporäre Produkte

## Historischer Hintergrund

Nicht alle Leistungen waren dauerhaft Bestandteil der Produktverwaltung. Sonderaktionen und Gutscheine sollten flexibel abgerechnet werden können.

## Fachliches Konzept

Reguläre Produkte werden dauerhaft gepflegt. Temporäre Produkte und Gutscheine werden getrennt verwaltet.

## Datenmodell

| Produkttyp | Speicherung |
|------------|-------------|
| Reguläre Produkte | `rechnung` |
| Temporäre Produkte | `rechnungsdummy` |

Die Zuordnung erfolgt über Rechnungsnummer und `rdaten_id`. Historisch fehlte eine Dublettenprüfung, wodurch identische temporäre Produkte mehrfach mit unterschiedlichen IDs gespeichert wurden.

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Die Trennung sollte verhindern, dass kurzfristige Leistungen den regulären Produktstamm verändern.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Ein gemeinsames Produktmodell mit Produkttypen wäre heute flexibler.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Historische Produkte bleiben erhalten; Mappingtabellen sichern die Rückverfolgbarkeit.

---

# 3. Dokumentarten

## Historischer Hintergrund

Im Laufe der Entwicklung kamen verschiedene Rechnungsmodi hinzu.

## Fachliches Konzept

Neben der normalen Rechnung existieren Proforma, Gutschrift, Storno und Zahlungsavis.

## Datenmodell

- Dokumentkopf: `rechnungsdetails` bzw. `p_rechnungsdetails`
- Positionsdaten: dokumentartspezifische Tabellen

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Separate Tabellen erleichterten die Erweiterung, ohne bestehende Logik anzupassen.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Ein gemeinsamer Dokumenttyp mit Status und Typkennzeichen würde dieselbe Fachlogik eleganter abbilden.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Dokumentarten bleiben fachlich erhalten, basieren intern jedoch auf einem gemeinsamen Modell.

---

# 4. Textsystem

## Historischer Hintergrund

Rechnungstexte sollten ohne Programmänderung anpassbar sein.

## Fachliches Konzept

Anreden, Anschriften, Rechnungstexte, rechtliche Hinweise und Grußformeln bilden gemeinsam ein konfigurierbares Textsystem.

## Datenmodell

Platzhalter wie `<SieIhrKind>` werden über `replacement` kontextabhängig ersetzt.

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Ziel war es, Texte nur einmal zu pflegen und automatisch an unterschiedliche Situationen anzupassen.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Dieses Konzept eignet sich hervorragend als Grundlage einer modernen Template-Engine für Dokumente, E-Mails und Benachrichtigungen.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Die bestehenden Platzhalter bleiben erhalten und werden in ein sprach- und kontextfähiges Vorlagensystem überführt.

---

# Zusammenfassung

Das Rechnungswesen von GAM zeigt exemplarisch die Entwicklung einer über Jahre gewachsenen Fachanwendung. Viele historische Entscheidungen entstanden aus praktischen Anforderungen und bilden die Grundlage für die Migration nach GAM 2.0.

