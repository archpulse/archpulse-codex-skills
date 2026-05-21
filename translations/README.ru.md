# Навыки Codex (Codex Skills)

Коллекция высокоэффективных, специализированных навыков для ИИ-агентов программирования, разработанных специально для OpenAI Codex. Эти навыки берут на себя когнитивную нагрузку, глубокий архитектурный анализ и сложные рабочие процессы разработчика.

## 🚀 Обзор навыков

| Навык | Описание | Категория |
| :--- | :--- | :--- |
| **[Semantic Security Auditor](../skills/semantic-security-auditor)** | Сканирование уязвимостей бизнес-логики на основе намерений. | Безопасность |
| **[Test Coverage Chaos Monkey](../skills/test-coverage-chaos-monkey)** | Поиск и генерация тестов для пограничных случаев ("Unhappy Paths"). | Тестирование |
| **[Onboarding Ghost](../skills/onboarding-ghost)** | Динамическая генерация архитектурной документации на основе графов. | Онбординг |
| **[IAM Least-Privilege Synthesizer](../skills/iam-least-privilege-synthesizer)** | Сопоставление политик IAM (Code-to-Cloud) с нулевым доверием. | DevOps |
| **[Flaky Test Autopsy Engine](../skills/flaky-test-autopsy-engine)** | Детерминированная отладка нестабильных тестов. | Отладка |
| **[Semantic Merge Negotiator](../skills/semantic-merge-conflict-negotiator)** | Разрешение конфликтов слияния Git на основе логики. | Git |
| **[Paradigm Shifter](../skills/paradigm-shifter)** | Структурный перенос кода между архитектурными парадигмами. | Архитектура |
| **[Memory Leak Patcher](../skills/memory-leak-profiler-patcher)** | Устранение утечек памяти в замыканиях и жизненном цикле. | Производительность |
| **[Legacy Characterization Net](../skills/legacy-characterization-net-builder)** | Генерация набора тестов для безопасного рефакторинга. | Наследие |
| **[Auto-Committer](../skills/auto-committer)** | Автоматические Conventional Commits с семантическим анализом. | Продуктивность |

## 📦 Установка

Чтобы установить навык:

\```bash
gemini skills install ../dist/<skill-name>.skill --scope user
/skills reload
\```

## 🛠️ Разработка

Каждый каталог навыка содержит:
- `SKILL.md`: Основная логика и инструкции для агента.
- `scripts/`: Детерминированные вспомогательные скрипты.
- `references/`: Отраслевые знания и схемы.
- `assets/`: Шаблоны и заготовки.

---
*Создано Codex Architect*
