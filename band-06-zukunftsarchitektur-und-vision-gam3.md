# GAM – Die Architektur einer modularen Unternehmenssoftware

> **Band 6 – Zukunftsarchitektur und Vision GAM 3.0**  
> Nachschlagewerk • Version 1.0

[← Band 5 – Datenmodell und Migration](band-05-datenmodell-und-migration.md) • **Band 7 – Architekturentscheidungen** *(folgt)*

---

## Inhaltsverzeichnis

- Einleitung
- Vom Monolithen zur modularen Plattform
- Gemeinsame Plattformdienste
- Modulverwaltung
- Langfristige Vision
- Zusammenfassung

---

# Einleitung

Band 6 beschreibt die langfristige Zielarchitektur von **GAM**. Er verbindet die Erfahrungen aus GAM 1.0 mit der Modernisierung in GAM 2.0 und formuliert die Vision einer modularen Plattform für GAM 3.0.

```mermaid
flowchart LR
    G1[GAM 1.0]
    G2[GAM 2.0]
    G3[GAM 3.0]

    G1 -->|Migration| G2
    G2 -->|Evolution| G3
```

---

# 1. Vom Monolithen zur modularen Plattform

## Historischer Hintergrund

Die ursprüngliche Anwendung entwickelte sich über viele Jahre als gemeinsames Projekt. Diese Architektur war für ihre Zeit zweckmäßig und stabil.

## Fachliches Konzept

Die fachlichen Module bleiben erhalten, werden technisch jedoch stärker voneinander entkoppelt.

## Architekturmodell

```mermaid
graph TD
    Core[Plattformkern]
    R[Rechnungswesen]
    G[Geräteverwaltung]
    A[Administration]
    P[Personal]

    Core --> R
    Core --> G
    Core --> A
    Core --> P
```

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Schon früh bestand der Wunsch, einzelne Bereiche unabhängig weiterentwickeln zu können.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Ein modularer Monolith bildet den idealen Zwischenschritt auf dem Weg zu einer serviceorientierten Plattform.

> [!IMPORTANT]
> **Vision GAM 3.0**  
> Klare Modulgrenzen und definierte Schnittstellen stehen im Mittelpunkt.

---

# 2. Gemeinsame Plattformdienste

## Historischer Hintergrund

Viele Funktionen wurden bereits in GAM 1.0 von mehreren Modulen gemeinsam genutzt.

## Plattformdienste

| Dienst | Aufgabe |
|--------|---------|
| Authentifizierung | Anmeldung |
| Organisation | Gesellschaften, Filialen |
| Übersetzungen | Internationalisierung |
| Konfiguration | Systemeinstellungen |
| Benachrichtigungen | Nachrichten und Ereignisse |

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Wiederverwendung gemeinsamer Funktionen war immer ein wichtiges Ziel.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Gemeinsame Dienste erhöhen Wartbarkeit, Testbarkeit und Erweiterbarkeit.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Plattformdienste werden schrittweise aus Fachmodulen herausgelöst.

---

# 3. Modulverwaltung

## Historischer Hintergrund

Die Idee, einzelne Module unabhängig aktualisieren zu können, entstand bereits während der Weiterentwicklung von GAM 1.0.

## Architekturmodell

```mermaid
flowchart LR
    Start --> Betrieb --> Update --> Neustart
```

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Änderungen an einem Modul sollten möglichst keine vollständige Neuinstallation des Gesamtsystems erfordern.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Modulstatus, Versionen und Abhängigkeiten werden zentral überwacht.

> [!IMPORTANT]
> **Vision GAM 3.0**  
> Module können unabhängig gestartet, gestoppt und aktualisiert werden.

---

# 4. Langfristige Vision

## Historischer Hintergrund

Die Modernisierung endet nicht mit GAM 2.0.

## Fachliches Konzept

Neue Module sollen sich ergänzen lassen, ohne bestehende Bereiche verändern zu müssen.

## Zielbild

- Gemeinsame Stammdaten
- Standardisierte APIs
- Klare Verantwortlichkeiten
- Austauschbare technische Komponenten
- Langfristig stabile Fachmodelle

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Die Fachlogik erwies sich als wesentlich langlebiger als die technische Plattform.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Evolution statt Neuentwicklung: Das Wissen aus GAM 1.0 bleibt Fundament der Plattform.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Jede Ausbaustufe bleibt produktiv nutzbar und baut auf der vorherigen auf.

---

# Zusammenfassung

Band 6 beschreibt die Zielarchitektur einer modularen Plattform. Er verbindet historische Erfahrungen mit einer langfristigen Vision für GAM 3.0.

## Lessons Learned

- Fachmodelle sind langlebiger als Frameworks.
- Module benötigen klare Verantwortlichkeiten.
- Gemeinsame Plattformdienste vermeiden Doppelentwicklungen.
- Evolution ist nachhaltiger als komplette Neuentwicklungen.
