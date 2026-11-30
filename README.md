# ai-native-skills

AI와 함께 서비스를 만들 때 쓰는 Claude 스킬 모음입니다. 스킬 하나가 폴더 하나입니다.

| 스킬 | 내용 |
| --- | --- |
| [`ui-patterns`](ui-patterns/) | 화면과 컴포넌트를 만들 때 UI 패턴을 고르는 기준과 React·TypeScript·Tailwind 코드 (523개 항목) |

## 쓰는 법

- Claude Code: 원하는 스킬 폴더를 `~/.claude/skills/` 아래에 복사합니다.
- 그 밖의 세션: 스킬의 `SKILL.md`가 이 저장소에서 필요한 파일만 읽어 옵니다.

## 스킬 추가 규칙

- 폴더 이름이 스킬 이름입니다. 안에 `SKILL.md`(짧은 길잡이), `references/`(필요할 때만 읽는 자료), `templates/`(복사해 쓰는 코드)를 둡니다.
- 다른 곳에서 가져온 자료는 출처와 라이선스를 그 스킬 폴더에 적습니다.

## 출처와 라이선스

`ui-patterns`의 내용과 코드는 [UI Pattern Atlas](https://github.com/ydj515/ui-pattern-atlas)(MIT, © 2026 ydj515)에서 가져와 정리했습니다. 라이선스 전문은 `ui-patterns/templates/LICENSE-ui-pattern-atlas.txt`에 있습니다.
