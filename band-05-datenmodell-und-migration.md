# GAM – Die Architektur einer modularen Unternehmenssoftware

> **Band 5 – Datenmodell und Migration**  
> Nachschlagewerk • Version 1.0

[← Band 4 – Administration](band-04-administration-organisation-und-systemverwaltung.md) • **Band 6 – Zukunftsarchitektur** *(folgt)*

---

## Inhaltsverzeichnis

- Einleitung
- Das Datenmodell als Abbild der Fachwelt
- Historische Doppelstrukturen
- Historische Entwicklungszweige
- Migrationsstrategie
- Zusammenfassung

---

# Einleitung

Band 5 beschreibt das fachliche Datenmodell von **GAM** und die Strategie für die Migration nach GAM 2.0. Im Mittelpunkt stehen nicht einzelne SQL-Tabellen, sondern ihre fachliche Bedeutung, ihre Beziehungen und die Erkenntnisse für ein modernes Zielmodell.

```mermaid
flowchart LR
    SD[Stammdaten]
    BD[Bewegungsdaten]
    MOD[Module]
    ZM[Zielmodell]

    SD --> MOD
    BD --> MOD
    MOD --> ZM
```

---

# 1. Das Datenmodell als Abbild der Fachwelt

## Historischer Hintergrund

Die Datenbank entstand über viele Jahre parallel zur Weiterentwicklung der Module. Neue Anforderungen wurden ergänzt, ohne bestehende Prozesse zu gefährden.

## Fachliches Konzept

Das Datenmodell verbindet Organisation, Rechnungswesen, Geräteverwaltung, Personal und weitere Fachbereiche.

## Datenmodell

| Stammdaten | Bewegungsdaten |
|------------|----------------|
| `filiale` | Rechnungen |
| `gesellschaft` | Aufgaben |
| `accounts` | Geräteereignisse |
| Produkte | Workflows |
| Übersetzungen | Dokumente |

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Stabilität des Produktivbetriebs hatte Vorrang. Erweiterungen wurden deshalb meist neben bestehenden Strukturen umgesetzt.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Fachmodell und technische Umsetzung werden künftig sauber getrennt. Mehrere historische Tabellen lassen sich auf gemeinsame Fachobjekte abbilden.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Die Migration orientiert sich am Fachmodell und nicht an einzelnen Tabellennamen.

---

# 2. Historische Doppelstrukturen

## Historischer Hintergrund

Mehrere Doppelstrukturen entstanden bewusst, um neue Funktionen einzuführen, ohne bestehende Prozesse zu verändern.

## Datenmodell

| Historische Struktur | Ziel |
|----------------------|------|
| `gesellschaft` / `rechnungsgesellschaft` | Erweiterung ohne Umbau |
| `rechnung` / `p_rechnung` | Dokumentarten |
| Reguläre / temporäre Produkte | Trennung des Produktstamms |

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Die gewählte Vorgehensweise reduzierte das Risiko bei Erweiterungen erheblich.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Viele Doppelstrukturen können auf gemeinsame Fachobjekte reduziert werden.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Historische Tabellen werden zunächst synchronisiert und anschließend schrittweise ersetzt.

---

# 3. Historische Entwicklungszweige

## Historischer Hintergrund

Nicht jede entwickelte Funktion wurde produktiv genutzt. Dennoch dokumentieren diese Bereiche wichtige Ideen.

## Datenmodell

| Bereich | Tabellen |
|---------|----------|
| Bestelltool | `geräte_neu`, `geräte_neu_vmaterial`, `verbrauchsmaterial` |
| Baumstruktur | `thetree` |
| Kassenbuch | `kassenbuch`, `kassenbuchoben` |

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Auch nicht produktive Module wurden vollständig entwickelt und getestet.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Diese Bereiche bleiben wertvolle Referenzen und Ideengeber.

> [!WARNING]
> **Historischer Hinweis**  
> Nicht produktiv eingesetzte Module gehören zur Projektgeschichte und werden dokumentiert, aber nicht automatisch migriert.

---

# 4. Migrationsstrategie

## Historischer Hintergrund

Mit GAM 2.0 wurde bewusst keine vollständige Neuentwicklung der Fachlogik angestrebt.

## Fachliches Konzept

Bewährte Konzepte bleiben erhalten. Modernisiert werden Architektur, Datenmodell und technische Plattform.

```mermaid
flowchart LR
    A[Analyse]
    Z[Zielmodell]
    K[Kompatibilität]
    S[Synchronisation]
    M[Ablösung Legacy]

    A --> Z --> K --> S --> M
```

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Bestehende Arbeitsabläufe sollten erhalten bleiben, technische Altlasten jedoch schrittweise verschwinden.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Evolution statt Revolution: Fachlogik bleibt stabil, die technische Basis wird modernisiert.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Die Migration erfolgt in klar definierten Etappen.

---

# Zusammenfassung

Das Datenmodell von GAM ist das Ergebnis einer langjährigen fachlichen Entwicklung. Seine Stärke liegt in der Abbildung realer Geschäftsprozesse und bildet die Grundlage für die Weiterentwicklung nach GAM 2.0 und darüber hinaus.

## Lessons Learned

- Fachmodelle sind langlebiger als technische Implementierungen.
- Abwärtskompatibilität war ein bewusstes Architekturziel.
- Historische Doppelstrukturen haben nachvollziehbare Ursachen.
- Migration sollte immer vom Fachmodell ausgehen – nicht von Tabellen.
