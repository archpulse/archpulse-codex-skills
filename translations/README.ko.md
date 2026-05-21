# Codex Skills

OpenAI Codex를 위해 특별히 설계된 AI 코딩 에이전트를 위한 고신호 및 독창적인 스킬 모음입니다. 이 스킬들은 인지적 오버헤드, 깊은 아키텍처 추론 및 복잡한 개발자 워크플로우를 처리합니다.

## 🚀 스킬 개요

| 스킬 | 설명 | 대상 |
| :--- | :--- | :--- |
| **[Semantic Security Auditor](../skills/semantic-security-auditor)** | 의도 기반의 비즈니스 로직 취약점 스캔. | 보안 |
| **[Test Coverage Chaos Monkey](../skills/test-coverage-chaos-monkey)** | 엣지 케이스("Unhappy Paths") 테스트 탐지 및 생성. | 테스트 |
| **[Onboarding Ghost](../skills/onboarding-ghost)** | 동적 그래프 기반 아키텍처 문서 생성. | 온보딩 |
| **[IAM Least-Privilege Synthesizer](../skills/iam-least-privilege-synthesizer)** | Code-to-Cloud 제로 트러스트 IAM 정책 매핑. | DevOps |
| **[Flaky Test Autopsy Engine](../skills/flaky-test-autopsy-engine)** | 비결정적 실패에 대한 결정적 디버깅. | 디버깅 |
| **[Semantic Merge Negotiator](../skills/semantic-merge-conflict-negotiator)** | 의도 기반 Git 병합 충돌 해결. | Git |
| **[Paradigm Shifter](../skills/paradigm-shifter)** | 아키텍처 패러다임 간의 구조적 변환. | 아키텍처 |
| **[Memory Leak Patcher](../skills/memory-leak-profiler-patcher)** | 클로저 및 생명주기 메모리 누수 해결. | 성능 |
| **[Legacy Characterization Net](../skills/legacy-characterization-net-builder)** | 안전한 리팩토링을 위한 테스트 스위트 생성. | 레거시 |
| **[Auto-Committer](../skills/auto-committer)** | 시맨틱 분석을 통한 자동 Conventional Commits. | 생산성 |

## 📦 설치

스킬 설치 방법:

\```bash
gemini skills install ../dist/<skill-name>.skill --scope user
/skills reload
\```

## 🛠️ 개발

각 스킬 디렉토리는 다음을 포함합니다:
- `SKILL.md`: 에이전트를 위한 핵심 로직 및 지침.
- `scripts/`: 결정적 헬퍼 스크립트.
- `references/`: 도메인 특정 지식 및 스키마.
- `assets/`: 템플릿 및 보일러플레이트.

---
*Codex Architect가 생성함*
