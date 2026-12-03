# AGENTS.md

이 저장소에서 게임을 이어서 고칠 때 지키는 작업 규칙이다. 기획, 규칙, 배포, 지금까지의 결정은 `HANDOVER.md`에 있다. 코드를 바꾸기 전에 그 문서를 읽는다.

플레이어에게 보이는 문구와 커밋 메시지는 한국어다.

## 지금 게임이 어디 있는가

실행되는 게임은 루트의 이 파일들이다.

| 파일 | 역할 |
| --- | --- |
| `index.html` | 유일한 페이지. `#app`에 `ui.ts`를 붙인다 |
| `ui.ts` | 화면, 연출, 타이틀, 튜토리얼 호출, 입력 |
| `tutorial.ts` | 첫 시작 뒤 한 번 뜨는 스포트라이트 도움말 |
| `card-art.ts` | 카드 앞면·뒷면 SVG |
| `game.ts` | 규칙. DOM을 모른다 |
| `data.js` | 수치, 카드 풀, 시작 덱, 짝 20개 |
| `data.d.ts` | `data.js`의 타입. export를 빼거나 더하면 여기를 같이 고친다 |
| `style.css` | 화면 스타일 |

`src/choice/`는 규칙을 다시 구현한 곳이 아니다. `game.ts`, `ui.ts`, `data.js`를 다시 export해서 예전 import 경로와 테스트를 살리는 파사드다. 규칙을 고칠 때 `src/choice/*.ts`에 로직을 복사하지 않는다.

`src/choice/retired/`, `retired/combat/`, `retired/cards/`는 폐기 기록이다. 빌드에 넣지 않고, 컴파일되게 고치지도 않는다. 각 폴더의 README가 왜 걷어냈는지 적고 있다.

`README.md`는 속성 재설계 이전 문서다. 시작 덱 20장, 보상/중립, 짝 11개, 진입점 `choice.html`이라고 적혀 있다. 그 설명으로 지금 게임을 고치지 않는다. 지금 기준은 `HANDOVER.md`와 `data.js`다.

`choice.html`은 `./`로 보내는 리다이렉트다. 페이지를 새로 만들지 않는다.

## 고치면 같이 볼 곳

- 수치와 짝 문구는 `data.js`만 고친다. `game.ts`에 같은 숫자를 다시 적지 않는다.
- 효과 종류를 추가하면 `game.ts`의 `Effect`, `applyEffect`, 그리고 짝 가중치가 보는 `effectsDrawFromDeck` / `effectsAddToDeck`를 함께 본다. 덱에서 꺼내거나 덱에 넣는 효과인데 여기 빠지면, 덱이 비었을 때의 추첨과 덱 두께 가중치가 그 짝을 잘못 분류한다.
- 화면 문구는 `ui.ts`와 `tutorial.ts`다. `ChoicePair.intent`는 화면에 나오지 않는다. 지워서 문장을 비우지 않는다.
- 카드 그림이 늘어나면 `card-art.ts`의 `LABEL`과 `FACES`에 같은 키를 넣는다.
- 규칙 변경은 `tests/`에 반영한다. 테스트가 깨졌다고 규칙을 테스트에 맞춰 되돌리지 않는다. 2026-12-03 기준으로 `npm test`는 100개 중 91개만 통과한다. 실패 9개는 `HANDOVER.md`의 "현재 문제"에 원인까지 적혀 있고, 대부분 옛 불변량을 아직 기대하는 테스트다.

## 실행

Node.js 22, npm. GitHub Actions도 Node 22를 쓴다.

```bash
npm install
npm run dev          # Vite. http://127.0.0.1:5173/  첫 화면은 타이틀
npm run typecheck    # tsc --noEmit
npm test             # vitest run. 위 9개 실패가 남아 있다
npm run build        # tsc 통과 후에만 vite build
npm run preview
npm run pack         # dist-artifact/index.html 과 choice.html (같은 단일 파일)
```

개발 서버의 base는 `/`다. `GITHUB_ACTIONS`가 있을 때만 base가 `/card-game/`가 된다. 로컬에서 그 환경 변수를 켜고 빌드하면 자산 경로가 Pages용으로 바뀐다.

재현이 필요하면 `ui.ts`의 `start()`가 시드를 `String(Date.now())`로 만든다. 화면에는 시드가 없다. 주소에 `?pair=<짝 id>`를 붙이면 첫 짝만 그 id로 고정된다. 예: `/?pair=shard-or-cleanse`.

## 타이틀과 세션

페이지가 로드되면 게임을 시작하지 않는다. `showTitle()`이 먼저다.

- `게임 시작`과 Enter가 `beginGame()`을 부른다. Enter는 종료 버튼에 포커스가 있으면 시작하지 않는다.
- 튜토리얼은 시작 뒤에만, `localStorage` 키 `card-game.tutorial-seen`이 없을 때만 연다. 타이틀에 떠 있으면 안 된다.
- `종료`는 `window.close()`를 호출하고, 탭이 안 닫히면 `이 탭을 닫으면 끝이다.`를 보여 준다.
- 진행 중 판에서 `타이틀`을 누르면 `이 판을 버릴까`를 묻는다. 이미 죽거나 탈출한 판은 묻지 않고 타이틀로 돌아간다.
- 타이틀로 돌아갈 때 진행 중인 카드 연출, 체력 연출, 엿보기 연출을 멈춘다. 연출 콜백이 타이틀 위에 보드를 다시 그리면 안 된다.
- 한 판은 저장하지 않는다. 새로고침하면 타이틀부터다.

## 무작위

규칙의 난수는 `game.ts`의 `Rng`(mulberry32)만 쓴다. `Math.random`을 규칙에 넣지 않는다.

예외는 화면 쪽에 이미 있다. 엿보기 연출의 자리 섞기와 `추적 포기`의 카드 선택은 `ui.ts`의 `Math.random`이다. `abandonFate()`는 시드 밖 난수로 같은 일을 하지만, 화면은 그 함수를 부르지 않는다. 재현이 필요한 결과를 이쪽에 더 얹지 않는다.

뽑기는 덱 맨 위가 아니다. `drawOne`은 덱에서 균등한 인덱스를 뽑는다. `sampleDeck`도 덱 전체를 섞어 `count`장을 고른다. 짝 문구의 "덱 맨 위"는 지금 구현과 다르다.

## 배포

GitHub Pages 워크플로 `.github/workflows/pages.yml`은 `claude/deckbuilding-roguelike-game-tvgj0l`에 push될 때만 그 브랜치 내용을 배포한다. `github-pages` 환경이 다른 브랜치의 배포를 거부한다. 기능 브랜치를 워크플로 트리거에 넣어도 빌드만 되고 deploy는 실패한다. 그 실패가 진행 중인 배포와 겹치면 `concurrency.group: pages`와 `cancel-in-progress: true` 때문에 라이브 배포가 취소될 수 있다.

라이브 주소는 https://legokht.github.io/card-game/ 이다. 응답 캐시는 약 10분이다.

이 저장소의 기본 브랜치(`origin/HEAD`)도 `claude/deckbuilding-roguelike-game-tvgj0l`이다. 타이틀 화면이 들어가 배포된 커밋은 `921e99f`다.

## 하지 말 것

- 보상/중립 카드, 자동 짝짓기, 레인 전투, 복합 시너지를 문서나 옛 커밋만 보고 되살리지 않는다. 복합 시너지는 넣었다가 코드에서 빠졌다. 빛은 지금 단독으로 체력을 채우고 덱에 저주를 넣는다.
- 저주를 시너지처럼 플레이어가 눌러 터뜨리게 바꾸지 않는다. 저주는 필드에 놓일 때 자동이고, 속성 시너지만 수동이다.
- 시너지 사용에 선택 횟수를 매기지 않는다. `useSynergy`는 `step`을 올리지 않는다. 다만 `settle`은 탄다. 어둠으로 죽을 수 있다.
- 죽은 뒤 탈출로 덮어쓰지 않는다. 체력 0이 탈출보다 먼저다.
- 파편을 덱에 넣는 순간 탈출 진척으로 세지 않는다. 진척은 `countShards(state.field)`다.
- `retired/`를 `tsconfig.json`의 `include`로 들이지 않는다.
