# Навички Codex (Codex Skills)

Колекція високоефективних, спеціалізованих навичок для ШІ-агентів програмування, розроблених спеціально для OpenAI Codex. Ці навички беруть на себе когнітивне навантаження, глибокий архітектурний аналіз та складні робочі процеси розробника.

## 🚀 Огляд навичок

| Навичка | Опис | Категорія |
| :--- | :--- | :--- |
| **[Semantic Security Auditor](../skills/semantic-security-auditor)** | Сканування вразливостей бізнес-логіки на основі намірів. | Безпека |
| **[Test Coverage Chaos Monkey](../skills/test-coverage-chaos-monkey)** | Пошук та генерація тестів для граничних випадків ("Unhappy Paths"). | Тестування |
| **[Onboarding Ghost](../skills/onboarding-ghost)** | Динамічна генерація архітектурної документації на основі графів. | Онбординг |
| **[IAM Least-Privilege Synthesizer](../skills/iam-least-privilege-synthesizer)** | Зіставлення політик IAM (Code-to-Cloud) з нульовою довірою. | DevOps |
| **[Flaky Test Autopsy Engine](../skills/flaky-test-autopsy-engine)** | Детерміноване налагодження нестабільних тестів. | Налагодження |
| **[Semantic Merge Negotiator](../skills/semantic-merge-conflict-negotiator)** | Вирішення конфліктів злиття Git на основі логіки. | Git |
| **[Paradigm Shifter](../skills/paradigm-shifter)** | Структурне перенесення коду між архітектурними парадигмами. | Архітектура |
| **[Memory Leak Patcher](../skills/memory-leak-profiler-patcher)** | Усунення витоків пам'яті в замиканнях та життєвому циклі. | Продуктивність |
| **[Legacy Characterization Net](../skills/legacy-characterization-net-builder)** | Генерація набору тестів для безпечного рефакторингу. | Спадщина |
| **[Auto-Committer](../skills/auto-committer)** | Автоматичні Conventional Commits з семантичним аналізом. | Продуктивність |

## 📦 Встановлення

Щоб встановити навичку:

\```bash
gemini skills install ../dist/<skill-name>.skill --scope user
/skills reload
\```

## 🛠️ Розробка

Кожен каталог навички містить:
- `SKILL.md`: Основна логіка та інструкції для агента.
- `scripts/`: Детерміновані допоміжні скрипти.
- `references/`: Галузеві знання та схеми.
- `assets/`: Шаблони та заготовки.

---
*Створено Codex Architect*
