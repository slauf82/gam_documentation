# GAM – Die Architektur einer modularen Unternehmenssoftware

> **Band 3 – Geräteverwaltung und Bestelltool**  
> Nachschlagewerk • Version 1.0

[← Band 2 – Rechnungswesen](band-02-rechnungswesen.md) • [Band 4 – Administration *(folgt)*](band-04-administration.md)

---

## Inhaltsverzeichnis

- Einleitung
- Die ursprüngliche Geräteverwaltung
- Prüfungen und Lebenszyklus
- Bestelltool für Verbrauchsmaterial
- Historische Neuentwicklung
- Zusammenfassung

---

# Einleitung

Die Geräteverwaltung gehörte zu den ältesten Modulen von **GAM**. Ziel war die Verwaltung medizinischer Geräte über ihren gesamten Lebenszyklus. Später entstand zusätzlich ein Bestelltool für Verbrauchsmaterialien, das technisch vollständig umgesetzt, jedoch nie produktiv eingeführt wurde.

```mermaid
flowchart LR
    G[Gerät]
    E[Einweisung]
    I[Inbetriebnahme]
    K[Kontrolle]

    G --> E
    G --> I
    G --> K
```

---

# 1. Die ursprüngliche Geräteverwaltung

## Historischer Hintergrund

Die Geräteverwaltung entstand früh im Projekt und bildete den Kern der technischen Dokumentation medizinischer Geräte.

## Fachliches Konzept

Verwaltet wurden Inventardaten, Hersteller, Seriennummern, Standorte sowie der vollständige Lebenszyklus eines Geräts.

## Datenmodell

| Fachobjekt | Tabelle |
|------------|----------|
| Gerät | `geräte` |
| Einweisung | `einweisung` |
| Inbetriebnahme | `inbetriebnahme` |
| Kontrolle | `kontrolle` |

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Ziel war nicht eine Inventarliste, sondern eine nachvollziehbare Historie jedes einzelnen Medizinprodukts.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Das Lebenszyklusmodell ist weiterhin fachlich überzeugend. Modernisiert werden sollte vor allem die technische Umsetzung.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Die bestehenden Fachobjekte werden übernommen und in ein modernes Datenmodell überführt.

---

# 2. Prüfungen und Lebenszyklus

## Historischer Hintergrund

Medizinprodukte unterliegen regelmäßigen Prüfungen und Dokumentationspflichten.

## Fachliches Konzept

Einweisungen, Inbetriebnahmen und Kontrollen wurden als eigenständige Ereignisse dokumentiert.

## Datenmodell

| Ereignis | Zweck |
|----------|-------|
| `einweisung` | Schulung und Einweisung |
| `inbetriebnahme` | Erstinbetriebnahme |
| `kontrolle` | Wiederkehrende Prüfungen |

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Die Trennung erleichterte Nachvollziehbarkeit und Dokumentation.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Heute würde man diese Vorgänge als gemeinsames Ereignismodell mit unterschiedlichen Ereignistypen modellieren.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Historische Ereignisse lassen sich ohne Informationsverlust übernehmen.

---

# 3. Bestelltool für Verbrauchsmaterial

## Historischer Hintergrund

Auf Wunsch entstand ein Modul, mit dem Verbrauchsmaterialien wie Toner oder Papier direkt einem Gerät zugeordnet und bestellt werden konnten.

## Fachliches Konzept

Das Bestelltool verband Geräte mit ihren Verbrauchsmaterialien und vereinfachte den Bestellprozess.

## Datenmodell

| Tabelle | Aufgabe |
|---------|---------|
| `geräte_neu` | Geräte des Bestelltools |
| `geräte_neu_vmaterial` | Zuordnung Gerät ↔ Verbrauchsmaterial |
| `verbrauchsmaterial` | Verbrauchsartikel |

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Das Modul war technisch vollständig und funktionierte, wurde organisatorisch jedoch nie eingeführt.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Die Grundidee ist weiterhin sinnvoll. Geräte, Verbrauchsmaterialien und Bestellungen würden heute als getrennte Fachobjekte modelliert.

> [!WARNING]
> **Historischer Hinweis**  
> Dieses Modul gehört zur Projektgeschichte, nicht zum produktiv eingesetzten Kernsystem.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Eine Datenmigration ist nicht erforderlich. Die Konzepte bleiben als Referenz erhalten.

---

# 4. Historische Neuentwicklung

## Historischer Hintergrund

Parallel zur bestehenden Geräteverwaltung wurde eine Neumodellierung vorbereitet. Bestandteil war auch die Tabelle `thetree`.

## Fachliches Konzept

Die neue Struktur sollte langfristig die bestehende Geräteverwaltung ersetzen, wurde jedoch nie produktiv genutzt.

## Datenmodell

- `geräte_neu`
- `thetree`

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Die Entwicklung wurde begonnen, obwohl die bestehende Lösung weiterhin erfolgreich im Einsatz war.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Diese Tabellen dokumentieren einen Entwicklungszweig und sind deshalb wertvolle historische Referenzen.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Sie werden nicht Bestandteil des neuen Kernmodells.

---

# Zusammenfassung

Die Geräteverwaltung zeigt den Unterschied zwischen einem langfristig produktiv eingesetzten Fachmodul und vollständig entwickelten, aber organisatorisch nicht eingeführten Erweiterungen.

## Lessons Learned

- Gemeinsame Stammdaten haben sich bewährt.
- Lebenszyklus statt Inventarliste war die richtige fachliche Entscheidung.
- Nicht jedes technisch fertige Modul wird organisatorisch eingeführt.
- Historische Entwicklungszweige liefern dennoch wertvolle Erkenntnisse für GAM 2.0 und GAM 3.0.
