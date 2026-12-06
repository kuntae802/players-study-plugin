# players-study

players_study(개인 학습 아카이브) 자료로 과외식 공부를 하는 Claude Code 플러그인.

**players_study 토큰이 없으면 쓸 수 없다.** 토큰은 players_study 웹에 로그인한 뒤 "내 설정"에서 발급한다.

- `.mcp.json`: players_study MCP(`archive`)를 설정한 서버 주소·토큰으로 연결한다. 진도와 학습 기록(확인 문답·내 질문·메모)도 이 연결로 서버의 내 마이페이지에 남는다.
- `skills/study/`: 과외식 공부 스킬. `/players-study:study`로 부르거나 "players_study로 공부하자"·"players_study 이어서 공부하자"라고 하면 켜진다. 쓰는 도구(읽기 9개, 진도·기록 8개)를 스킬을 부른 세션 동안 미리 허용해 공부 중에 허용 창이 뜨지 않게 한다. 이 플러그인의 도구(`mcp__plugin_players-study_archive__…`)만 쓰고, 한 세션에 다른 아카이브 연결이 같이 보여도 그 도구는 쓰지 않는다.

설치(Claude Code 세션 안 — 터미널의 `claude plugin install`은 설정 칸을 묻지 않는다):

```
/plugin marketplace add kuntae802/players-study-plugin
/plugin install players-study@players-plugins
```

설치할 때 서버 주소(기본값 `https://kuntae802.mooo.com/players_study/mcp` 그대로)와 토큰(players_study 웹 → 내 설정에서 발급)을 묻는다. 설치한 뒤 Claude Code를 다시 시작한다. 토큰을 바꾸려면 `/plugin` → 설치된 플러그인 → players-study → 설정.

0.2.0: 교재 그림을 이미지로 받는 읽기 도구 `get_figure`를 허용 도구에 추가했다.

판 올리기(터미널): `claude plugin marketplace update players-plugins` 뒤 `claude plugin update players-study@players-plugins`. 새 판은 다음 세션부터 쓴다(열려 있는 세션은 `/reload-plugins`).
