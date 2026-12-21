# Nuri Market

누리 앱의 마켓 목록입니다. 앱은 `themes.json`과 `plugins.json`을 읽습니다.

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

## 플러그인 (manifest)

`plugins.json`의 `plugins` 배열 항목 하나가 플러그인 하나의 manifest입니다. 플러그인 기능은 앱 안에 들어 있고, 마켓은 목록과 정보만 줍니다. 앱은 코드를 받아 실행하지 않습니다.

| 필드 | 설명 |
|---|---|
| `id` | 소문자·숫자·`-`, 40자 이하 |
| `type` | `plugin` |
| `category` | 플러그인 유형. 지금은 `ai` |
| `feature` | 켜질 앱 기능. 지금은 `mcp`, `ai-agent` (앱이 모르는 값이면 목록에 안 보임) |
| `name` | 60자 이하. 글자 하나 또는 `{ "en", "ko", "ja" }` (`en` 필수) |
| `description` | 200자 이하. `name`과 같은 형식 |
| `author`, `version` | 60자 이하. `version`을 올리면 앱에 "새 버전 받기"가 보임 |
| `requires` | 먼저 있어야 하는 플러그인 `id` 목록. 설치할 때 함께 설치됨 |

플러그인은 워크스페이스마다 설치하고, 개인 워크스페이스에만 설치할 수 있습니다.
