# Nuri Market

누리 앱의 마켓 목록입니다. 앱은 `themes.json` 하나만 읽습니다.

## 테마 추가하기

`themes.json`의 `themes` 배열에 항목을 하나 넣고 Pull Request를 보내 주세요.

| 필드 | 설명 |
|---|---|
| `id` | 소문자·숫자·`-`, 40자 이하, 겹치면 안 됨 |
| `name`, `author` | 60자 이하 |
| `version` | 바꿀 때마다 올리면 앱에 "새 버전 받기"가 보임 |
| `scheme` | `light` 또는 `dark` |
| `colors` | 아래 색 이름에 `#rrggbb` 또는 `rgb(...)` 값 |

필수 색: `canvas` `surface` `surface-2` `field` `line` `line-strong` `fg` `fg-muted` `fg-subtle` `accent` `accent-fg` `accent-hover`

선택 색(없으면 `scheme`의 기본값): `scrim` `priority-urgent` `priority-high` `priority-medium` `priority-low` `habit` `tag-sky` `tag-violet` `tag-orange` `tag-teal` `tag-amber` `tag-rose` `tag-emerald`

색 값 말고 다른 글자는 앱이 받지 않습니다.
