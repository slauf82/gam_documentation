# GAM – Die Architektur einer modularen Unternehmenssoftware

> **Band 4 – Administration, Organisation und Systemverwaltung**  
> Nachschlagewerk • Version 1.0

[← Band 3 – Geräteverwaltung](band-03-geraeteverwaltung-und-bestelltool.md) • **Band 5 – Datenmodell** *(folgt)*

---

## Inhaltsverzeichnis

- Einleitung
- Benutzer und Anwendungen
- Organisation: Gesellschaften und Filialen
- Übersetzungen und Konfiguration
- Aufgaben und Freigaben
- Administration als Fundament
- Zusammenfassung

---

# Einleitung

Die Administration bildet den organisatorischen Kern von **GAM**. Sie stellt gemeinsame Dienste bereit, auf denen nahezu alle Fachmodule aufbauen.

```mermaid
graph TD
    ADM[Administration]
    ACC[Benutzer]
    ORG[Organisation]
    I18N[Übersetzungen]
    WF[Workflows]

    ADM --> ACC
    ADM --> ORG
    ADM --> I18N
    ADM --> WF
```

---

# 1. Benutzer und Anwendungen

## Historischer Hintergrund

Mit zunehmender Größe von GAM mussten Benutzer, Berechtigungen und Anwendungen zentral verwaltet werden.

## Fachliches Konzept

Benutzer konnten mehreren Anwendungen und organisatorischen Bereichen zugeordnet werden.

## Datenmodell

| Fachobjekt | Tabellen |
|------------|----------|
| Benutzer | `accounts` |
| Anwendungen | `application` |
| Zuordnungen | `userapplication` |

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Neue Module sollten ohne Änderungen an der Benutzerverwaltung integriert werden können.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Eine zentrale Authentifizierung bleibt sinnvoll. Ergänzt werden Rollen, Rechte, 2FA und Passkeys.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Das Benutzerkonzept bleibt erhalten und wird technisch modernisiert.

---

# 2. Organisation: Gesellschaften und Filialen

## Historischer Hintergrund

Die Geräteverwaltung führte früh `gesellschaft` ein. Später ergänzte das Rechnungswesen `rechnungsgesellschaft`. Die Tabelle `filiale` wurde dagegen von Anfang an gemeinsam genutzt.

## Datenmodell

| Tabelle | Aufgabe |
|---------|---------|
| `gesellschaft` | Organisationsstammdaten |
| `rechnungsgesellschaft` | Rechnungsbezogene Erweiterung |
| `filiale` | Gemeinsame Standorte |
| `rechnungsgesellschaft_filiale` | Zuordnung |

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Die zweite Gesellschaftstabelle entstand aus Gründen der Abwärtskompatibilität.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Ein gemeinsames Gesellschaftsmodell mit Erweiterungen ersetzt künftig die Doppelstruktur.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Historische Tabellen bleiben zunächst als Kompatibilitätsschicht bestehen.

---

# 3. Übersetzungen und Konfiguration

## Historischer Hintergrund

Mehrsprachigkeit sollte ohne Quellcodeänderungen erweitert werden.

## Datenmodell

| Bereich | Tabellen |
|---------|----------|
| Übersetzungen | `translation_german`, `translation_english`, `translation_french`, `translation_ukrainian` |
| Platzhalter | `replacement` |

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Die Trennung nach Sprachen vereinfachte die Pflege.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Ein gemeinsames Internationalisierungsmodell mit Sprachcode ist flexibler und behält das Template-Konzept bei.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Die Übersetzungen werden in ein modernes I18N-System überführt.

---

# 4. Aufgaben und Freigaben

## Historischer Hintergrund

Mit steigender Zahl organisatorischer Abläufe entstanden die Module **Aufgaben** und **Freigabe**.

## Datenmodell

| Modul | Tabelle |
|-------|---------|
| Aufgaben | `aufgaben` |
| Freigaben | `freigabe` |

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Die getrennten Module konnten unabhängig voneinander weiterentwickelt werden.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Beide Module können auf einer gemeinsamen Workflow-Plattform basieren.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Die Workflows bleiben erhalten und erhalten ein gemeinsames Framework.

---

# 5. Administration als Fundament

## Historischer Hintergrund

Mit jedem neuen Modul wuchs die Bedeutung einer zentralen Administration.

## Datenmodell

- `accounts`
- `application`
- Organisation
- Übersetzungen
- Konfiguration

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Ziel war eine Infrastruktur, in die neue Module ohne großen Aufwand integriert werden konnten.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Diese Idee bildet weiterhin den Plattformkern von GAM 2.0 und später GAM 3.0.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Die Administration entwickelt sich zum zentralen Plattformdienst.

---

# Zusammenfassung

Die Administration zeigt, dass gemeinsame Stammdaten und Dienste schon früh als Fundament der Plattform verstanden wurden.

## Lessons Learned

- Gemeinsame Stammdaten reduzieren Doppelpflege.
- Zentrale Authentifizierung erleichtert die Erweiterbarkeit.
- Übersetzungen und Templates gehören zur Plattform, nicht zu einzelnen Modulen.
- Die Administration ist die Basis aller Fachmodule und entwickelt sich in GAM 2.0 zum Plattformkern.
