# moonsun-meta-skills

Claude Code / Codex 용 **메타 스킬** 모음입니다. AI에게 매번 지시하는 프롬프트가 아니라, **AI가 일하는 방식 자체를 설계**하는 스킬들이에요.

각 스킬은 `SKILL.md` 하나로 정의되며, 맨 위 프론트매터(`name`, `description`)를 보고 Claude Code가 상황에 맞게 자동으로 불러옵니다. `/스킬이름` 으로 직접 호출할 수도 있습니다.

## 포함된 스킬

| 스킬 | 설명 |
|------|------|
| **blueprint** | 에이전트 시스템 설계서 생성기. 자동화하려는 작업을 인터뷰한 뒤, LLM/코드 경계·폴더 구조·에이전트 아키텍처까지 담은 구현 설계 문서를 만든다. |
| **deep-dive** | 소크라테스식 인터뷰로 스펙을 심화. blueprint 결과를 검증·보강하거나 요구사항을 정리할 때. |
| **autoresearch** | 스킬/에이전트를 반복 실행·평가·변이하며 자동 최적화 (Karpathy autoresearch 방법론). |
| **reflect** | 작업 세션 마무리. 결과 요약, 결정 식별, 메모리/문서 업데이트, 후속 액션 정리. |
| **bootstrap-agent** | 새 개인 에이전트 워크스페이스 초기화. 어시스턴트 정체성 세팅, 첫 실행 메모리 파일 생성. |
| **claudeclaw** | Claude Code Channels 텔레그램 연동 설치 가이드 (Bun→봇 생성→플러그인→페어링→보안). |

## 추천 워크플로우

```
blueprint  →  deep-dive  →  [구현]  →  autoresearch  →  reflect
```
새 환경이면 먼저 `bootstrap-agent` 로 워크스페이스를 세팅하세요.

## 설치

스킬 폴더를 자신의 `~/.claude/skills/` 에 복사하면 됩니다.

**macOS / Linux**
```bash
git clone https://github.com/<your-username>/moonsun-meta-skills.git
cp -R moonsun-meta-skills/.claude/skills/* ~/.claude/skills/
```

**Windows (PowerShell)**
```powershell
git clone https://github.com/<your-username>/moonsun-meta-skills.git
Copy-Item -Recurse moonsun-meta-skills\.claude\skills\* $HOME\.claude\skills\
```

복사 후 Claude Code를 다시 시작하면 스킬이 로드됩니다. 개별 스킬만 원하면 해당 폴더 하나만 복사하세요.

## 새 스킬 추가하기

이 저장소는 스킬을 계속 모아가는 컬렉션입니다. 새 스킬은 `.claude/skills/` 아래에 폴더로 추가하세요.
```
.claude/skills/my-skill/
└─ SKILL.md          # 필수. 맨 위에 name/description 프론트매터
   references/       # 선택. 긴 가이드·템플릿·스크립트
```
`SKILL.md` 예시:
```markdown
---
name: my-skill
description: 언제 이 스킬을 써야 하는지 한 줄로. (Claude가 이 문장으로 로드 여부를 판단함)
---

# My Skill
## Overview
...하는 일...
```

## 출처 / Credits

`blueprint`, `deep-dive`, `autoresearch`, `reflect` 스킬은
[byungjunjang/jangpm-meta-skills](https://github.com/byungjunjang/jangpm-meta-skills)
(MIT) 에서 가져와 포함했습니다. 원저자에게 감사드립니다.

## 라이선스

MIT
