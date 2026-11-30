# players-study-plugin

players_study 개인 학습 아카이브 플러그인 마켓플레이스(`players-plugins`). Claude Code 전용이다. internal-study-plugin 0.2.2(0946ffe)에서 갈라냈다.

- 플러그인: `plugin/players-study` — players_study MCP 연결, 과외식 공부 스킬(`/players-study:study`), 진도·학습 기록(서버의 내 마이페이지)

## 쓰기 전에 — 토큰

**players_study 토큰이 없으면 쓸 수 없다.** 토큰은 players_study 웹에 로그인한 뒤 "내 설정"에서 발급한다. 계정이 없으면 플러그인을 설치해도 연결되지 않는다.

## 설치

Claude Code 세션 안에서 한다(터미널의 `claude plugin install`은 설정 칸을 묻지 않아 토큰이 비게 된다).

1. 마켓플레이스를 더한다: `/plugin marketplace add kuntae802/players-study-plugin`
2. 플러그인을 설치한다: `/plugin install players-study@players-plugins` — 설정 두 칸을 묻는다.
   - 서버 주소(`server_url`): 기본값 `https://kuntae802.mooo.com/players_study/mcp`를 그대로 둔다.
   - 토큰(`api_token`): players_study 웹 → 내 설정에서 발급한 토큰. 입력은 가려지고, 설정 파일이 아니라 비밀 저장소에 남는다.
3. Claude Code를 다시 시작한다.
4. "players_study로 공부하자"라고 하거나 `/players-study:study`로 시작한다.

토큰을 바꾸거나 빠진 칸을 채우려면 세션에서 `/plugin` → 설치된 플러그인 → players-study → 설정을 연다. 바꾼 뒤에는 Claude Code를 다시 시작한다.

## 판 올리기

`claude plugin marketplace update players-plugins` 뒤 `claude plugin update players-study@players-plugins`. 새 판은 다음 세션부터 쓴다(열려 있는 세션은 `/reload-plugins`).

## 시험(고치는 사람만)

저장소 루트에서 `node --test tests/*.test.mjs`. 플러그인을 쓰는 데는 Node가 필요 없다.
