# GAM – Die Architektur einer modularen Unternehmenssoftware

> **Band 7 – Architekturentscheidungen, Glossar und Referenz**  
> Nachschlagewerk • Version 1.0

[← Band 6 – Zukunftsarchitektur und Vision GAM 3.0](band-06-zukunftsarchitektur-und-vision-gam3.md)

---

## Inhaltsverzeichnis

- Einleitung
- Architecture Decision Records (ADR)
- Glossar und Fachbegriffe
- Referenzarchitektur
- Dokumentation als Bestandteil der Software
- Abschluss

---

# Einleitung

Band 7 bildet den Abschluss des Grundwerks. Er dokumentiert die grundlegenden Architekturentscheidungen, zentrale Fachbegriffe und die langfristigen Leitlinien für die Weiterentwicklung von **GAM**.

```mermaid
graph TD
    B1[Band 1]
    B2[Band 2]
    B3[Band 3]
    B4[Band 4]
    B5[Band 5]
    B6[Band 6]
    B7[Band 7]

    B1-->B7
    B2-->B7
    B3-->B7
    B4-->B7
    B5-->B7
    B6-->B7
```

---

# 1. Architekturentscheidungen (ADR)

## Historischer Hintergrund

Viele Architekturentscheidungen entstanden aus praktischen Anforderungen und mussten den laufenden Betrieb berücksichtigen.

## Referenzmodell

| Architekturentscheidung | Zweck |
|--------------------------|-------|
| Gemeinsame Filialstammdaten | Einheitliche Organisation |
| `gesellschaft` / `rechnungsgesellschaft` | Abwärtskompatibilität |
| Template-System | Flexible Dokumenterzeugung |
| Reguläre / temporäre Produkte | Trennung des Produktstamms |
| Modulare Weiterentwicklung | Erweiterbarkeit |

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Oberstes Ziel war es, bestehende produktive Abläufe nicht zu gefährden.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Architekturentscheidungen sollten dauerhaft dokumentiert werden, damit ihre Hintergründe nachvollziehbar bleiben.

> [!IMPORTANT]
> **Weiterentwicklung**  
> Jede wesentliche Architekturentscheidung sollte künftig als ADR dokumentiert werden.

---

# 2. Glossar und Fachbegriffe

## Fachliches Konzept

Ein gemeinsames Glossar sorgt für eine einheitliche Sprache innerhalb des Projekts.

| Begriff | Bedeutung |
|----------|-----------|
| Filiale | Gemeinsamer organisatorischer Stammdatensatz |
| Rechnungsgesellschaft | Historische Erweiterung des Rechnungswesens |
| Replacement | Platzhalter- und Template-System |
| STK / MTK | Prüfarten im Gerätebereich |
| ACQ, AMAE, EPBLN, EPGS, KBL, KZM, KZT, HCP | Gesellschaftskürzel |

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Viele Begriffe stammen unmittelbar aus dem Praxisalltag.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Ein gepflegtes Glossar erleichtert Wartung und Einarbeitung neuer Entwickler.

---

# 3. Referenzarchitektur

## Zielbild

```mermaid
graph LR
    CORE[Plattformkern]
    ADMIN[Administration]
    BILL[Rechnungswesen]
    DEV[Geräteverwaltung]
    DATA[Datenmodell]

    CORE --> ADMIN
    CORE --> BILL
    CORE --> DEV
    CORE --> DATA
```

Die Referenzarchitektur verbindet Module, Stammdaten, Plattformdienste und Workflows zu einem konsistenten Gesamtmodell.

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Viele Module nutzten bereits dieselben organisatorischen Informationen gemeinsam.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Alle zukünftigen Module sollten sich an dieser Referenzarchitektur orientieren.

---

# 4. Dokumentation als Bestandteil der Software

## Historischer Hintergrund

Historisches Wissen geht in Softwareprojekten häufig verloren.

## Fachliches Konzept

Dokumentation ist Teil der Softwarequalität und kein nachträgliches Anhängsel.

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Viele Hintergründe wären aus Quellcode oder Datenbank allein nicht mehr rekonstruierbar gewesen.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Die Kombination aus Historie, Entwicklerkommentar und Architekturbetrachtung bewahrt Wissen langfristig.

> [!IMPORTANT]
> **Weiterentwicklung**  
> Die Dokumentation wird gemeinsam mit der Software versioniert und weiterentwickelt.

---

# Abschluss

Mit Band 7 ist das Grundgerüst der GAM-Dokumentation vollständig.

## Lessons Learned

- Dokumentation ist Teil der Architektur.
- Entscheidungen sollten nachvollziehbar begründet werden.
- Fachwissen ist genauso wertvoll wie Quellcode.
- Die sieben Bände bilden gemeinsam eine langfristige Referenz für GAM.
