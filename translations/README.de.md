# Codex Skills

Eine Sammlung von hocheffektiven, spezialisierten Skills für KI-Coding-Agenten, die speziell für OpenAI Codex entwickelt wurden. Diese Skills übernehmen kognitiven Overhead, tiefgreifende architektonische Überlegungen und komplexe Entwickler-Workflows.

## 🚀 Skills-Übersicht

| Skill | Beschreibung | Ziel |
| :--- | :--- | :--- |
| **[Semantic Security Auditor](../skills/semantic-security-auditor)** | Intent-basierte Sicherheitsüberprüfung der Geschäftslogik. | Sicherheit |
| **[Test Coverage Chaos Monkey](../skills/test-coverage-chaos-monkey)** | Erkennung und Generierung von Edge-Case-Tests ("Unhappy Paths"). | Testen |
| **[Onboarding Ghost](../skills/onboarding-ghost)** | Dynamische, graphbasierte Generierung von Architektur-Dokumentation. | Onboarding |
| **[IAM Least-Privilege Synthesizer](../skills/iam-least-privilege-synthesizer)** | Code-to-Cloud Zero Trust IAM-Policy-Mapping. | DevOps |
| **[Flaky Test Autopsy Engine](../skills/flaky-test-autopsy-engine)** | Deterministisches Debugging für nicht-deterministische Fehler. | Debugging |
| **[Semantic Merge Negotiator](../skills/semantic-merge-conflict-negotiator)** | Intent-basierte Git-Konfliktlösung. | Git |
| **[Paradigm Shifter](../skills/paradigm-shifter)** | Strukturelle Übersetzung zwischen Architekturparadigmen. | Architektur |
| **[Memory Leak Patcher](../skills/memory-leak-profiler-patcher)** | Behebung von Speicherlecks in Closures und Lebenszyklen. | Performance |
| **[Legacy Characterization Net](../skills/legacy-characterization-net-builder)** | Generierung von Testsuites für sicheres Refactoring. | Legacy |
| **[Auto-Committer](../skills/auto-committer)** | Automatisierte Conventional Commits mit semantischer Analyse. | Produktivität |

## 📦 Installation

So installieren Sie einen Skill:

\```bash
gemini skills install ../dist/<skill-name>.skill --scope user
/skills reload
\```

## 🛠️ Entwicklung

Jedes Skill-Verzeichnis enthält:
- `SKILL.md`: Die Kernlogik und Anweisungen für den Agenten.
- `scripts/`: Deterministische Hilfsskripte.
- `references/`: Domänenspezifisches Wissen und Schemata.
- `assets/`: Vorlagen und Boilerplate.

---
*Generiert von Codex Architect*
