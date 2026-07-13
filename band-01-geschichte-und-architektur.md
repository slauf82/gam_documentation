
# GAM – Die Architektur einer modularen Unternehmenssoftware

> **Band 1 – Geschichte und Architektur**  
> Nachschlagewerk • Version 3.0

---

## Vorwort

Dieses Werk dokumentiert die fachliche Architektur von **GAM**. Es verbindet historische Hintergründe, technische Zusammenhänge und Architekturentscheidungen. Ziel ist nicht nur die Beschreibung des Systems, sondern die Bewahrung des Wissens, warum GAM in seiner heutigen Form entstanden ist.

---

# 1. Wie GAM entstand

## Historischer Hintergrund

Ausgangspunkt waren konkrete organisatorische Anforderungen einer medizinischen Einrichtung. Es gab keinen Plan, ein ERP-System zu entwickeln. Stattdessen wurde jede neue Anforderung als weiteres Modul in das bestehende System integriert.

## Fachliches Konzept

Dieses Kapitel beschreibt den fachlichen Zweck und die organisatorische Motivation. Die technische Umsetzung wird in den Folgebänden detailliert erläutert.

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Neue Module entstanden immer aus einem realen Bedarf. Wichtig war, den laufenden Betrieb nicht zu stören. Deshalb wurden Erweiterungen bevorzugt neben bestehende Strukturen gesetzt.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Die organische Entwicklung erklärt viele historische Doppelstrukturen. Für GAM 2.0 sollen diese verstanden und nur dort vereinheitlicht werden, wo dies fachlich sinnvoll ist.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Bewährte Fachlogik wird übernommen. Historische Doppelstrukturen werden nur dort vereinheitlicht, wo dies ohne Verlust fachlicher Informationen möglich ist.

---

# 2. Architekturprinzipien

## Historischer Hintergrund

Schon früh wurden gemeinsame Stammdaten verwendet. Die **Filiale** war ein zentraler Stammdatensatz für mehrere Module. Fachwissen wurde möglichst in Datenmodellen und Konfigurationen statt im Quellcode abgelegt.

## Fachliches Konzept

Dieses Kapitel beschreibt den fachlichen Zweck und die organisatorische Motivation.

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Die gemeinsame Nutzung der Tabelle `filiale` war bewusst gewählt. Die spätere Tabelle `rechnungsgesellschaft` entstand erst, als das Rechnungsprogramm ergänzt wurde.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Die gemeinsame Nutzung der Filiale ist bis heute vorbildlich. Gesellschaft und Rechnungsgesellschaft sollten künftig in einem gemeinsamen Modell mit Erweiterungen zusammengeführt werden.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Bewährte Fachlogik wird übernommen. Historische Doppelstrukturen werden nur dort vereinheitlicht, wo dies ohne Verlust fachlicher Informationen möglich ist.

---

# 3. Module statt Einzelprogramme

## Historischer Hintergrund

GAM entwickelte sich zu einer Plattform mit Modulen für Rechnungswesen, Geräteverwaltung, Personal, Arbeitsplätze, Aufgaben, Freigaben, Übersetzungen, Lager und Administration.

## Fachliches Konzept

Dieses Kapitel beschreibt den fachlichen Zweck und die organisatorische Motivation.

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Auch Module wie das Bestelltool oder das Kassenbuch wurden vollständig entwickelt, obwohl sie später kaum oder gar nicht produktiv genutzt wurden.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Die Architektur zeigt, dass GAM bereits früh modular gedacht wurde. GAM 3.0 kann diese Idee konsequent mit technisch entkoppelten Modulen fortführen.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Bewährte Fachlogik wird übernommen. Historische Doppelstrukturen werden nur dort vereinheitlicht, wo dies ohne Verlust fachlicher Informationen möglich ist.

---

# 4. Historische Besonderheiten

## Historischer Hintergrund

Einige Tabellen sind nur mit ihrer Entstehungsgeschichte verständlich: `rechnungsgesellschaft`, `rechnungsdummy`, `replacement`, `geräte_neu` oder `thetree`.

## Fachliches Konzept

Dieses Kapitel beschreibt den fachlichen Zweck und die organisatorische Motivation.

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Jede dieser Strukturen entstand aus einer konkreten Anforderung. Keine davon war zufällig.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> Heute würden viele dieser Konzepte anders implementiert, die fachlichen Ideen bleiben jedoch wertvoll und werden in GAM 2.0 übernommen.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Bewährte Fachlogik wird übernommen. Historische Doppelstrukturen werden nur dort vereinheitlicht, wo dies ohne Verlust fachlicher Informationen möglich ist.

---

# 5. Warum GAM 2.0?

## Historischer Hintergrund

Die Modernisierung ersetzt nicht die Fachlogik, sondern die technische Basis. Ziel ist eine wartbare, modulare Plattform mit gemeinsamem Datenmodell.

## Fachliches Konzept

Dieses Kapitel beschreibt den fachlichen Zweck und die organisatorische Motivation.

> [!NOTE]
> **Entwicklerkommentar (GAM 1.0)**  
> Die Erfahrungen aus GAM 1.0 sind die wichtigste Grundlage. Die Migration soll Bewährtes erhalten und historische Altlasten schrittweise reduzieren.

> [!TIP]
> **Architekturbetrachtung (heute)**  
> GAM 2.0 ist eine Evolution, keine Revolution. GAM 3.0 soll daraus eine vollständig modulare Plattform machen.

> [!IMPORTANT]
> **Migration nach GAM 2.0**  
> Bewährte Fachlogik wird übernommen. Historische Doppelstrukturen werden nur dort vereinheitlicht, wo dies ohne Verlust fachlicher Informationen möglich ist.

---

# Nachschlagehinweise

Jedes weitere Kapitel der Dokumentation folgt demselben Aufbau:

1. Historischer Hintergrund
2. Fachliches Konzept
3. Datenmodell
4. Entwicklerkommentar (GAM 1.0)
5. Architekturbetrachtung (heute)
6. Migration nach GAM 2.0

Dadurch eignet sich die Dokumentation sowohl zum fortlaufenden Lesen als auch als Nachschlagewerk für einzelne Module.
