# Security Policy

> **Response times:** This is a small open-source project. All response times named in this repository are goals, not commitments.
>
> **Antwortzeiten:** Dies ist ein kleines Open-Source-Projekt. Alle in diesem Repository genannten Antwortzeiten sind Ziele, keine Zusagen.

[English](#english) | [Deutsch](#deutsch)

---

## English

### Supported Versions

The following versions of `system-auditor` currently receive security updates and maintenance:

| Version | Supported          | Status                                 |
| ------- | ------------------ | -------------------------------------- |
| `0.9.x` | :white_check_mark: | Active release & security maintenance  |
| `< 0.9` | :x:                | Superseded; please upgrade             |

---

### Core Security & Privacy Invariants

`system-auditor` is engineered from the ground up for strict local-first and high-assurance multi-host environments:

1. **100% Local-First & Zero-Egress**:
   - `system-auditor` executes entirely offline using Python's standard library.
   - It contains zero network dependencies, zero telemetry, zero analytics tracking, and zero remote logging.
   - No data, tokens, file paths, or audit metrics are ever transmitted over external networks.

2. **Unprivileged User-Mode Execution (Non-Elevation)**:
   - `system-auditor` operates strictly within standard unprivileged user permissions.
   - It does not require administrative or root privileges, and does not perform kernel-level interventions or system modifications.

3. **Safe File System Boundaries & Secret Isolation**:
   - The auditor parses configuration files and structured report markdown headers.
   - It does not parse or export API tokens, SSH keys, credentials, or private cryptographic material.
   - Audited paths are treated defensively as read-only inspection targets.

4. **Write-Guard Race Protection (Zero-Lock Coordination)**:
   - Parallel audits across hosts are the premise of meta-auditing, not a collision.
   - When saving aggregated meta-reports via `write_meta`, the tool re-reads the destination file and rejects writes if on-disk data already rests on a superset of planned inputs. This prevents stale overwrite races without introducing external lock daemons.

5. **Meeting Point (`reports_dir`) Hygiene**:
   - The shared reports directory should reside in a trusted, access-controlled synchronization folder shared among authorized host machines.

---

### Reporting a Vulnerability

If you discover a potential security vulnerability, privilege escalation path, or data isolation issue in `system-auditor`:

- **GitHub Security Advisory**: [Report a Vulnerability](https://github.com/open201miles/system-auditor/security/advisories/new)
- **Fallback if the link above shows no reporting form** (private reporting is not enabled for this repository): open a [detail-free security contact request](https://github.com/open201miles/system-auditor/issues/new?title=Security%20contact%20request) that contains only the words "Security contact request" - no vulnerability details, logs, paths or data. A maintainer will then arrange a private channel.
- There is currently no monitored security mailbox; please do not report by e-mail and never put vulnerability details into a public issue.

Please include:
1. Steps to reproduce or a minimal proof-of-concept.
2. Operating system, Python version, and `system-auditor` version.
3. Impact assessment and suggested remediation if known.

We aim to acknowledge incoming reports within **24 to 48 hours**, to provide an initial triage assessment within **5 business days**, and to coordinate disclosure and patch releases via GitHub Security Advisories. These are best-effort maintainer targets, not a contractual guarantee.

---

## Deutsch

### Unterstützte Versionen

Folgende Versionen von `system-auditor` erhalten aktiv Sicherheits- und Wartungsaktualisierungen:

| Version | Unterstützt        | Status                                      |
| ------- | ------------------ | ------------------------------------------- |
| `0.9.x` | :white_check_mark: | Aktive Version & Sicherheitswartung         |
| `< 0.9` | :x:                | Abgelöst; bitte auf aktuelle Version heben  |

---

### Sicherheits- und Datenschutz-Invarianten

`system-auditor` folgt strengen Grundsätzen für belegbare, lokale Multi-Host-Sicherheit:

1. **100% Local-First & Zero-Egress**:
   - `system-auditor` läuft vollständig offline und nutzt ausschließlich die Python-Standardbibliothek.
   - Keine Netzwerkabhängigkeiten, keine Telemetrie, keine Nutzungsstatistiken und keine externen Serveranfragen.
   - Keine Daten, Dateipfade, Token oder Audit-Befunde verlassen jemals die lokale Umgebung.

2. **Unprivilegierter User-Mode (Non-Elevation)**:
   - `system-auditor` benötigt keinerlei Administrator- oder Root-Rechte.
   - Es greift nicht modifizierend in Systemkerne oder privilegierte Systembereiche ein.

3. **Dateisystem-Grenzen & Geheimnisschutz**:
   - Der Auditor liest Konfigurationen und strukturierte Markdown-Berichtsköpfe.
   - Es werden keine API-Schlüssel, Passwörter, SSH-Keys oder kryptographische Geheimnisse verarbeitet oder exportiert.
   - Geprüfte Domänen werden grundsätzlich nur lesend inspiziert.

4. **Schreibsicherung gegen Race Conditions (Write-Guard)**:
   - Parallele Audits verschiedener Rechner sind die Voraussetzung für Meta-Audits, keine Kollision.
   - Vor dem Schreiben eines aggregierten Berichts (`write_meta`) liest das Werkzeug den Zielstand erneut und verweigert die Ausgabe, falls auf der Platte bereits eine Obermenge der Eingaben vorliegt. Dies schützt vor Überschreibungen ohne externe Lock-Dienste.

5. **Treffpunkt-Hygiene (`reports_dir`)**:
   - Das geteilte Berichtsverzeichnis sollte in einem vertrauenswürdigen, zugriffsgeschützten Synchronisationsordner liegen.

---

### Sicherheitslücke melden

Wenn Sie eine Sicherheitslücke oder ein Datenschutzproblem in `system-auditor` feststellen:

- **GitHub Security Advisory**: [Sicherheitslücke melden](https://github.com/open201miles/system-auditor/security/advisories/new)
- **Ausweichweg, falls der Link oben kein Meldeformular zeigt** (private Meldungen sind für dieses Repository nicht aktiviert): eine [detailfreie Sicherheitskontakt-Anfrage](https://github.com/open201miles/system-auditor/issues/new?title=Security%20contact%20request) eröffnen, die nur die Worte „Security contact request“ enthält - keine Schwachstellendetails, Logs, Pfade oder Daten. Ein Maintainer vereinbart dann einen vertraulichen Kanal.
- Derzeit gibt es kein überwachtes Postfach für Sicherheitsmeldungen; bitte nicht per E-Mail melden und niemals Schwachstellendetails in ein öffentliches Issue schreiben.

Wir streben an, Erstmeldungen innerhalb von **24 bis 48 Stunden** zu bestätigen, innerhalb von **5 Werktagen** eine qualifizierte Triage-Einschätzung zu geben und Patches über GitHub Security Advisories koordiniert bereitzustellen. Dies sind Best-Effort-Ziele der Maintainer, keine vertragliche Zusage.
