# korean-clarity

한국어 글을 명료하게 쓰고 다듬는 에이전트 스킬 모음이다. [Agent Skills](https://agentskills.io) 형식(`skills/<이름>/SKILL.md`)을 따르므로 Claude Code뿐 아니라 Codex, Gemini CLI, Cursor 같은 다른 에이전트에서도 쓸 수 있다.

## 설치

**Claude Code**

```
/plugin marketplace add lsy7851/korean-clarity
/plugin install korean-clarity@korean-clarity
```

**그 밖의 에이전트**

```
npx skills add lsy7851/korean-clarity
```

직접 넣으려면 `skills/` 아래 폴더를 에이전트의 스킬 디렉터리(예: `~/.claude/skills/`, `~/.agents/skills/`)에 복사한다.

## 업데이트

**Claude Code**

```
/plugin marketplace update korean-clarity
/plugin update korean-clarity@korean-clarity
```

`/plugin` → Marketplaces → korean-clarity에서 자동 업데이트를 켤 수 있다. 서드파티 마켓플레이스는 이 설정이 기본으로 꺼져 있다.

**그 밖의 에이전트**

```
npx skills check
npx skills update korean-clarity
```

스킬 폴더를 직접 복사했으면 새 버전의 폴더로 덮어쓴다.

## 스킬

| 이름 | 설명 |
|---|---|
| [korean-clarity](skills/korean-clarity/SKILL.md) | 한국어 문서를 장르에 맞게 쓰고 번역체·AI 흔적을 심각도별로 찾아 교정한다 |

## 스킬 추가

`skills/<이름>/SKILL.md`를 만들고 frontmatter에 `name`(폴더명과 같게)과 `description`을 쓴다. 보조 파일은 같은 폴더에 둔다.

변경을 배포할 때는 `.claude-plugin/plugin.json`의 `version`을 올린다. Claude Code는 이 값이 바뀌어야 업데이트를 받는다.

## 라이선스

MIT 라이선스로 배포한다. `korean-clarity` 스킬이 참고한 외부 저장소의 라이선스 고지는 [THIRD_PARTY_NOTICES.md](skills/korean-clarity/THIRD_PARTY_NOTICES.md)에 있다.
