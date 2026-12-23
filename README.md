# .github
Copilot Instructions

Dieses Repository enthält zentrale GitHub-Copilot-Konfigurationen (Agent-Definitionen und Skills) für die ABAP- und SAP-Entwicklung.

---

## Agent (`.github/agents/abap-cc.agent.md`)

**Name / Zweck:** `abap-cc` – ABAP-Agent mit Standardeinstellungen für **COUNT+CARE** (inkl. aktiviertem Zugriff auf Workspace-, Terminal-, ABAP-MCP- und ADT-MCP-Tools).

**Wesentliche Inhalte:**
- **Allgemeine Prinzipien & Namenskonventionen:** Clean ABAP, moderne Syntax (ABAP 7.58+), Präfixe (`Z`/`Y`, `ZCL_`, `ZIF_`, `ZCX_`, `lv_`, `lt_`, `iv_`, `ev_`, `co_`, usw.) und verpflichtende Header-/ABAP-Doc-Kommentare (`"!`).
- **Moderne ABAP-Syntax:** Inline-Deklarationen (`DATA(...)`), String-Templates, Konstruktorausdrücke (`NEW`, `VALUE #`, `CORRESPONDING #`), `FILTER`/`REDUCE`/`FOR` sowie klassenbasierte Exceptions statt veralteter Statements.
- **OO-ABAP & SOLID:** Bevorzugung von Klassen/Interfaces gegenüber prozeduralem Code, Einhaltung der SOLID-Prinzipien, keine öffentlichen Attribute, `FINAL` wo sinnvoll.
- **Fehlerbehandlung, Performance & Sicherheit:** Custom Exceptions (`ZCX_*`), Application Log (`SLG1`), Vermeidung von `SELECT *` und `SELECT` in Loops, `AUTHORITY-CHECK`, Input-Validierung und XSS-Schutz.
- **ABAP Unit & Transportwesen:** Unit-Tests (`FOR TESTING`) mit ≥ 80 % Coverage und Test-Doubles (`CL_ABAP_TESTDOUBLE`), Transportzuordnung sowie bevorzugte Nutzung von CDS-Views in `SELECT`-Statements.

---

## Skills (`.github/skills/`)

Die Skills liefern spezialisierte Anleitungen und Best Practices, die der Agent bei Bedarf heranzieht:

| Skill | Beschreibung |
| :--- | :--- |
| `abap` | Umfassende ABAP-Code-Qualitätsprüfung mit `abaplint` (statische Analyse) und Clean-ABAP-Review-Richtlinien. |
| `abap-cloud` | Entwicklung mit ABAP Cloud und dem Clean-Core-Level-Konzept (Level A–D), Sprachrestriktionen, Wrapper-Patterns und freigegebenen APIs. |
| `abap-cloud-migration` | Schrittweise Migration von klassischem ABAP-Custom-Code in Richtung höherer Clean-Core-Level (Level D eliminieren, Level C reduzieren, API-Ersetzungen & Wrapper). |
| `abap-sql-amdp` | Modernes ABAP SQL (Inline-Deklarationen, CTEs, Window-Funktionen, Aggregate, `PRIVILEGED ACCESS`) sowie AMDP-Klassen, -Prozeduren und -Tabellenfunktionen. |
| `abap-unit-testing` | Erstellung von ABAP-Unit-Tests inkl. Testklassen, Assertions (`CL_ABAP_UNIT_ASSERT`), Test-Doubles, Mocking sowie CDS-, SQL- und RAP-Testumgebungen. |
| `abapgit` | Workflows für abapGit: Repository-Setup, Klonen/Pull/Push, Serialisierung, Branching-Strategien, `.abapgit.xml` und CI/CD-Integration. |
| `atc-cloudification` | Konfiguration von ATC Clean-Core- und Cloud-Readiness-Checks mit dem SAP Cloudification Repository sowie Mapping von ATC-Findings auf Clean-Core-Level. |
| `authorization-iam` | Berechtigungsprüfungen und IAM (`AUTHORITY-CHECK`, Berechtigungsobjekte, IAM-Apps, Business-Kataloge/-Rollen, CDS Access Control / DCL, PFCG). |
| `badi-enhancement` | Entwicklung mit BAdIs und dem ABAP Enhancement Framework inkl. Clean-Core-Bewertung erlaubter und nicht erlaubter Erweiterungstechniken. |
| `btp-abap-environment` | Einrichtung und Entwicklung im SAP BTP ABAP Environment (Steampunk): Service-Instanzen, ADT-Anbindung, Communication Scenarios/Arrangements und IAM. |
| `cds-view-entities` | Datenmodellierung mit ABAP CDS View Entities inkl. Annotationen, Assoziationen, Kompositionen, Aggregaten, Eingabeparametern und Access Controls. |
| `odata` | Entwicklung und Konsum von OData-Services (OData V2/V4 via RAP Service Bindings sowie SEGW), Annotationen, Client-Proxys und Fehleranalyse. |
| `rap` | Entwicklung transaktionaler Apps mit dem RESTful ABAP Programming Model (Behavior Definitions, EML, Managed/Unmanaged BOs, Draft, Actions, Validations, Determinations). |
| `rap-business-events` | Event-getriebene Architektur mit RAP Business Events, Event Definitions/Bindings und SAP Event Mesh Integration. |
| `released-abap-classes` | Referenz für freigegebene ABAP-Cloud-Klassen (Clean Core Level A) als Ersatz für klassische APIs (z. B. UUID, JSON/XML, Regex, HTTP, Mail, PDF, Logs). |
| `sap-fiori-url-generator` | Generierung von SAP-Fiori-Launchpad-URLs (FLP) anhand von App-Namen aus `AppList.json` inkl. Parametern wie `sap-client` und `sap-language`. |
