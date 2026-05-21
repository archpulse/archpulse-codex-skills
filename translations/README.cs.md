# Codex Skills

Sbírka vysoce signálních a názorových dovedností pro AI kódovací agenty, speciálně navržená pro OpenAI Codex. Tyto dovednosti zvládají kognitivní režii, hluboké architektonické uvažování a komplexní vývojářské pracovní postupy.

## 🚀 Přehled dovedností

| Dovednost | Popis | Cíl |
| :--- | :--- | :--- |
| **[Semantic Security Auditor](../skills/semantic-security-auditor)** | Skenování zranitelností obchodní logiky založené na záměru. | Bezpečnost |
| **[Test Coverage Chaos Monkey](../skills/test-coverage-chaos-monkey)** | Detekce a generování testů pro okrajové případy ("Unhappy Paths"). | Testování |
| **[Onboarding Ghost](../skills/onboarding-ghost)** | Dynamické generování architektonické dokumentace založené na grafech. | Onboarding |
| **[IAM Least-Privilege Synthesizer](../skills/iam-least-privilege-synthesizer)** | Mapování politik IAM (Code-to-Cloud) s nulovou důvěrou. | DevOps |
| **[Flaky Test Autopsy Engine](../skills/flaky-test-autopsy-engine)** | Deterministické ladění pro nedeterministická selhání. | Ladění |
| **[Semantic Merge Negotiator](../skills/semantic-merge-conflict-negotiator)** | Řešení konfliktů při sloučení v Gitu založené na záměru. | Git |
| **[Paradigm Shifter](../skills/paradigm-shifter)** | Strukturální překlad mezi architektonickými paradigmaty. | Architektura |
| **[Memory Leak Patcher](../skills/memory-leak-profiler-patcher)** | Řešení úniků paměti v uzávěrech a životním cyklu. | Výkon |
| **[Legacy Characterization Net](../skills/legacy-characterization-net-builder)** | Generování testovací sady pro bezpečný refaktoring. | Legacy |
| **[Auto-Committer](../skills/auto-committer)** | Automatizované Conventional Commits se sémantickou analýzou. | Produktivita |

## 📦 Instalace

Instalace dovednosti:

\```bash
gemini skills install ../dist/<skill-name>.skill --scope user
/skills reload
\```

## 🛠️ Vývoj

Každý adresář dovednosti obsahuje:
- `SKILL.md`: Hlavní logika a instrukce pro agenta.
- `scripts/`: Deterministické pomocné skripty.
- `references/`: Specifické znalosti a schémata domény.
- `assets/`: Šablony a boilerplate.

---
*Generováno Codex Architect*
