# 추가개발요건 세션 분할 계획 (기준: 추가개발요건_260813.txt)

## 0. 공통 규칙 — 아래 모든 세션 프롬프트에 이미 반영되어 있음

### 브랜치 전략
두 저장소(`FrontEnd`, `BackEnd`)는 **별도 git repo**이고 둘 다 현재 `dev` 브랜치다.
**두 repo의 규칙이 다르다:**

- **FrontEnd — `dev`에서 직접 작업한다.** 브랜치를 새로 파지 않고 `dev`에 바로 커밋·푸시한다.
- **BackEnd — `dev`에 직접 커밋하지 않는다.** 세션마다 `dev`에서 `feat/*` 브랜치를 끊고, 끝나면 `dev`로 PR을 올린다.

```bash
# FrontEnd
git checkout dev && git pull origin dev
# ... 작업 ...
git push origin dev

# BackEnd
git checkout dev && git pull origin dev
git checkout -b feat/<이름>
# ... 작업 ...
git push -u origin feat/<이름>
gh pr create --base dev --title "feat: ..." --body "..."
```

| 세션 | FrontEnd | BackEnd 브랜치 |
|---|---|---|
| S1 인증 | `dev` 직접 | `feat/auth` |
| S2 에디터+공지+토론 | `dev` 직접 | `feat/notice`, `feat/discussion` |
| S3 시즌+랭킹 | `dev` 직접 | `feat/season-detail`, `feat/ranking-scope` |
| S4 IDE 패널 + 무결성 | `dev` 직접 | `feat/solve-events` |
| S5 랜딩 + 메인 | `dev` 직접 | — |
| S6 디자인 개편 | `dev` 직접 | — |

BackEnd 에서 한 세션에 브랜치가 2개면 **순차로** 만든다(첫 브랜치 PR을 올린 뒤 `dev`에서 다음 브랜치 분기). 한 브랜치에 두 기능을 섞지 않는다.

FrontEnd 는 `dev` 직접 작업이라 되돌리기가 어렵다. 그 대신 **커밋을 기능 단위로 잘게 쪼개고**, 각 커밋이 `npm run build` 를 통과한 상태로 남긴다.

### 인수인계
각 세션 종료 시 `FrontEnd/docs/PROGRESS.md`에 항목을 추가한다. 다음 세션은 그 파일을 먼저 읽는다.

### 현재 상태 (프롬프트가 전제하는 사실)
- API 모드는 `.env.development`의 `VITE_USE_MOCK=hybrid`. `src/api/index.ts`의 `hybridApi`에 **백엔드 구현이 끝난 메서드만** `realApi.*`로 한 줄씩 옮기는 구조.
- `src/api/real.ts`는 **모든 메서드가 이미 작성돼 있다.** 막힌 쪽은 백엔드 구현이다.
- 백엔드 구현 완료: `/dashboard`, `/seasons`, `/seasons/{id}`, `/seasons/{id}/problems`, `/problems/{id}`, `/problems/{id}/open`, `/runs`, `/submissions`, `/rankings`.
- 백엔드 미구현: `/me`, `/auth/*`, `/seasons/current`, `/users/{handle}`, `/me/title`, `/problems/{id}/discussions`, `/solve-sessions/{id}/events`, 공지 전체. (`notice` 패키지는 껍데기만 존재)
- API 계약 원본: `FrontEnd/docs/BACKEND_INTEGRATION.md`(670줄). 새 엔드포인트를 만들면 **같은 PR에서 이 문서를 갱신**한다.

---

## S1. 인증 기반 (요건 2)

> **브랜치**: FrontEnd `dev` 직접, BackEnd `feat/auth`

```
GrindAlgorithm 프로젝트의 로그인/회원가입 기능을 구현한다. (추가개발요건 2번)

[시작 전]
- FrontEnd/docs/PROGRESS.md 와 FrontEnd/docs/BACKEND_INTEGRATION.md 의 1.2~1.4, 2.1~2.3 절을 먼저 읽어라.
- 브랜치 규칙: FrontEnd 는 dev 에서 직접 작업한다(브랜치 새로 파지 말 것).
  BackEnd 는 dev 에서 feat/auth 브랜치를 새로 만들고 작업하며 dev 에 직접 커밋 금지.

[백엔드 — BackEnd/ , 브랜치 feat/auth]
- com.example.springboot.auth 패키지를 example 패키지 구조(controller / service / serviceImpl /
  repository / entity / dto, static of() 변환)를 그대로 따라 신설한다.
- 구현 엔드포인트: POST /api/v1/auth/signup, POST /api/v1/auth/login,
  POST /api/v1/auth/logout, GET /api/v1/me
- 세션 쿠키 방식(BACKEND_INTEGRATION.md 1.2절). 비밀번호는 기존 BCryptPasswordEncoder 빈 사용.
- SecurityConfig 의 permitAll 목록에 signup / login 추가.
- 주의: 응답 봉투 불일치를 이 브랜치에서 해결한다.
  백엔드 ResponseResult(resultCode 0000/9999) vs 프론트가 기대하는 { error: { code, message } }.
  둘 중 하나로 통일하고 어느 쪽으로 정했는지 BACKEND_INTEGRATION.md 1.4절에 반영해라.
  프론트 src/api/http.ts 의 파싱과 반드시 맞을 것.

[프론트 — FrontEnd/ , dev 직접]
- src/api/client.ts 에 signup 메서드 추가 → real.ts 와 mock/ 양쪽 구현.
- src/pages/LoginPage.tsx 에 회원가입 폼/탭 추가.
- src/context/AuthContext.tsx 가 GET /me 로 세션을 복원하도록 정리하고 RequireAuth 동작 확인.
- 실서버로 검증되면 src/api/index.ts 의 hybridApi 에 getMe / login / logout / signup 을 realApi 로 옮긴다.

[하지 말 것]
- 관리자 권한/역할 체계는 여기서 만들지 마라 (S2에서 공지 기능과 함께).
- OAuth2(GitHub/Google)는 이번 범위 밖이다. 기존 목 동작을 유지해라.
- 디자인은 손대지 마라 (S6).

[완료 기준]
- VITE_USE_MOCK=hybrid 에서 가입 → 로그인 → 새로고침 세션 유지 → 로그아웃이 실서버로 동작.
- FrontEnd: dev 에 커밋 후 푸시(빌드 통과 상태). BackEnd: feat/auth → dev PR.
- docs/PROGRESS.md 에 확정한 에러 봉투 형식과 세션 쿠키 설정을 기록한다.
```

---

## S2. 공통 에디터 → 관리자 공지 + 토론 참여 (요건 3, 4)

> **브랜치**: FrontEnd `dev` 직접, BackEnd `feat/notice` → 이후 `feat/discussion`
> 3번과 4번을 한 세션에 묶는 유일한 이유는 **에디터를 두 벌 만들지 않기 위해서**다.

```
GrindAlgorithm 에 관리자 공지 작성(요건 3)과 토론 참여(요건 4)를 구현한다.
두 기능이 같은 에디터를 쓰므로 반드시 공통 에디터를 먼저 만든다.

[시작 전]
- docs/PROGRESS.md 와 docs/BACKEND_INTEGRATION.md 2.14절(토론)을 읽어라.
  S1 에서 확정한 인증 방식과 에러 봉투 형식을 그대로 따른다.
- FrontEnd 는 dev 에서 직접 작업(브랜치 새로 파지 말 것).
  BackEnd 는 dev 에서 feat/notice 브랜치로 시작.

[1단계 — 공통 에디터 (FrontEnd dev)]
- src/components/Editor.tsx 하나만 만든다. 공지와 토론이 이걸 공유한다.
- 라이브러리 선택은 네가 결정하되, 후보(마크다운 textarea+preview / TipTap / Toast UI)의
  번들 크기와 의존성을 비교해 한 줄 근거를 남겨라.
  알고리즘 사이트이므로 코드블록 하이라이팅은 필수 요건이다.
- XSS 는 저장 시점이 아니라 렌더 시점에 sanitize 한다.

[2단계 — 관리자 공지 (BackEnd feat/notice + FrontEnd dev)]
- 백엔드: 비어 있는 com.example.springboot.notice 패키지를 example 구조대로 채운다.
  GET /api/v1/notices, GET /api/v1/notices/{id}, POST / PUT / DELETE (관리자 전용).
- 역할(ROLE_ADMIN) 검사를 SecurityConfig 에 추가한다.
- 프론트: src/pages/AdminPage.tsx 신설 + App.tsx 에 /admin 라우트(관리자만).
  Nav 노출도 권한 기준으로 건다.

[3단계 — 토론 참여 (BackEnd feat/discussion + FrontEnd dev)]
- BackEnd 는 feat/notice PR 을 올린 뒤 dev 에서 feat/discussion 브랜치를 새로 판다.
  한 브랜치에 섞지 마라. FrontEnd 는 계속 dev 에서 작업하되 공지 / 토론 커밋을 분리한다.
- 백엔드: 기존 GET 계약 + POST /api/v1/problems/{problemId}/discussions.
  주의: "정답자만 열람/작성 가능"(2.14절) 제약을 서버에서 강제해라.
- 프론트: src/pages/DiscussionPage.tsx 에 Editor 를 붙여 작성 / 목록 갱신을 구현.

[하지 말 것]
- 대댓글, 좋아요, 신고 기능은 범위 밖이다.
- 에디터를 페이지별로 복사하지 마라. 하나를 재사용한다.

[완료 기준]
- 공지 CRUD 가 관리자 계정에서만 되고 일반 계정은 403.
- 비정답자의 토론 작성이 서버에서 거부되는 것을 확인.
- BACKEND_INTEGRATION.md 에 /notices 절과 토론 POST 를 추가.
- FrontEnd: dev 에 커밋 후 푸시. BackEnd: dev 대상 PR 2개(feat/notice, feat/discussion).
```

---

## S3. 시즌 상세 + 랭킹 마감 (요건 5, 9)

> **브랜치**: FrontEnd `dev` 직접, BackEnd `feat/season-detail` → `feat/ranking-scope`
> 시즌 목록/랭킹 기본은 **이미 실서버로 동작 중**이다. 남은 구멍만 메운다.

```
GrindAlgorithm 시즌 탭 API(요건 5)와 랭킹(요건 9)의 남은 부분을 마감한다.

[시작 전]
- 이미 구현되어 hybridApi 에 올라간 것: getSeasons, getSeason, getSeasonProblems, getRanking.
  다시 만들지 마라.
- 남은 구멍: GET /seasons/current (getCurrentSeasonDetail), 랭킹 scope=overall|friends,
  프로필 GET /users/{handle}, PUT /me/title.
- docs/BACKEND_INTEGRATION.md 의 2.5-b, 2.13, 2.15, 2.16 절과
  4절(점수·티어·하락 계산은 전부 백엔드)을 읽어라.

[백엔드 — BackEnd, feat/season-detail]
- GET /api/v1/seasons/current : SeasonDetailResponse 계약대로 구현.
- GET /api/v1/users/{handle}, PUT /api/v1/me/title 구현.
- 티어 / 점수 / 하락 계산은 서버 책임이다. 프론트로 계산을 넘기지 마라.

[백엔드 — BackEnd, feat/ranking-scope (위 PR 을 올린 뒤 dev 에서 분기)]
- GET /api/v1/rankings?scope=overall 및 scope=friends 를 완성한다(현재는 season 위주).
- friends 의 정의가 스펙에 없으면 구현 전에 사용자에게 확인하고,
  확인 전까지는 overall 까지만 구현한 뒤 남은 부분을 PROGRESS.md 에 적어라.

[프론트 — FrontEnd, dev 직접]
- SeasonPage / RankingPage / ProfilePage 를 실 응답에 맞춰 정리.
- 검증된 메서드를 src/api/index.ts 의 hybridApi 에 한 줄씩 옮긴다.

[하지 말 것]
- 랭킹 UI 를 새로 디자인하지 마라 (S6).
- 채점 서비스(요건 1)는 다른 담당자 몫이다. submissions 채점 로직을 건드리지 마라.

[완료 기준]
- 세 scope 의 랭킹과 프로필 / 대표 칭호 변경이 실서버로 동작
  (friends 가 미정이면 그 사유가 문서화되어 있을 것).
- FrontEnd: dev 에 커밋 후 푸시. BackEnd: dev 대상 PR 2개.
```

---

## S4. IDE 패널 리사이즈 + 무결성 서버 적재 (요건 22, 23)

> **브랜치**: FrontEnd `dev` 직접, BackEnd `feat/solve-events`
> 이 세션의 두 작업은 서로 독립적이다. 다만 FrontEnd 가 `dev` 직접 작업이라 A와 B를 **동시에 돌리지는 마라**(같은 브랜치에서 충돌한다). A → B 순서로 진행하고 커밋만 분리한다.

```
GrindAlgorithm 의 IDE 패널 크기 조절(요건 22)과 풀이 무결성 기록 서버 적재(요건 23)를 구현한다.

[시작 전] docs/PROGRESS.md 와 BACKEND_INTEGRATION.md 2.17절(부정행위 신호 배치)을 읽어라.

[A. IDE 패널 리사이즈 — FrontEnd dev]
- src/pages/IDEPage.tsx 의 문제 / 에디터 / 결과 패널을 드래그로 크기 조절 가능하게 한다.
- 외부 라이브러리 없이 되는 규모면 직접 구현하고, 쓸 거면 react-resizable-panels 정도로 최소한만.
- 마지막 비율을 localStorage 에 저장해 재진입 시 복원한다. 최소 폭 가드는 필수다(0으로 접히면 안 됨).
- 모바일 / 좁은 화면에서는 기존 세로 스택 레이아웃을 유지한다.
- 프론트 단독 작업이다. API 추가 없음.

[B. 무결성 서버 적재 — FrontEnd dev + BackEnd feat/solve-events]
- 프론트 src/antiCheat/ 에는 이미 detector.ts / useAntiCheat.ts / IntegrityIndicator.tsx 가 있고
  api.reportSolveEvents 와 real.ts 구현도 존재한다. 막힌 쪽은 백엔드다.
- 백엔드: POST /api/v1/solve-sessions/{solveSessionId}/events 를 example 패키지 구조대로 신설.
  배치 페이로드를 적재하고, 해당 풀이 세션의 소유자 본인만 기록 가능하도록 서버에서 강제한다.
- 이벤트는 원본 그대로 적재한다. 이 브랜치에서 "부정행위 판정" 로직까지 만들지 마라. 적재까지가 범위다.
- 적재가 확인되면 hybridApi 의 reportSolveEvents 를 realApi 로 옮긴다.

[완료 기준]
- 패널 비율이 새로고침 후에도 유지되고 최소 폭이 지켜진다.
- IDE 에서 발생한 이벤트가 DB 에 실제로 쌓이는 것을 확인한다(쿼리 결과를 근거로 제시할 것).
- FrontEnd: dev 에서 A 커밋과 B 커밋을 분리해 푸시. BackEnd: feat/solve-events → dev PR.
```

---

## S5. 랜딩 페이지 + 메인 화면 (요건 26, 25)

> **브랜치**: FrontEnd `dev` 직접 (백엔드 작업 없음)

```
GrindAlgorithm 의 랜딩 페이지(요건 26)와 메인 화면 정리(요건 25)를 구현한다. 프론트 단독 작업이다.

[시작 전] docs/PROGRESS.md 를 읽어라. FrontEnd dev 에서 직접 작업한다(브랜치 새로 파지 말 것).

[라우팅 — 요건 26]
- 현재 src/App.tsx 는 "/" 가 RequireAuth 안의 HomePage 다. 이걸 바꾼다.
  - "/"     → 신규 LandingPage (비로그인 공개)
  - "/home" → 기존 HomePage (RequireAuth 유지)
  - 이미 로그인한 사용자가 "/" 로 오면 /home 으로 리다이렉트.
  - 기존 "*" → "/" 리다이렉트가 로그인 사용자에게 이상해지지 않는지 확인할 것.
- Nav / TabBar 의 홈 링크를 /home 으로 갱신한다(홈 탭 자체는 유지).

[메인 화면 — 요건 25 "오늘의 추천"]
- 요건서에 "기능 정의 필요 / 없애도 됨, 대신 대체 UI 구성 필요" 라고 되어 있다.
- 새 API 가 필요한 추천 로직은 만들지 마라.
  기존 GET /dashboard 응답에 이미 있는 데이터로 채울 수 있는 대체 블록을 제안하고 구현해라
  (예: 미해결 문제 이어풀기, 시즌 남은 기간, 최근 제출 현황).
- /dashboard 응답에 없는 필드가 필요하면 구현하지 말고 PROGRESS.md 에 "백엔드 필요"로 남겨라.

[하지 말 것]
- 전면 디자인 개편은 S6 이다. 여기서는 라우팅과 블록 구성까지만.

[완료 기준]
- 비로그인 상태 root 접속 → 랜딩, 로그인 상태 root 접속 → /home.
- 오늘의 추천 자리가 빈 채로 남지 않는다.
- 빌드 통과 상태로 dev 에 커밋 후 푸시.
```

---

## S6. 프론트 디자인 개편 (요건 21) — 반드시 마지막, 단독

> **브랜치**: FrontEnd `dev` 직접 (백엔드 작업 없음)
> 전 파일을 훑기 때문에 다른 세션이 진행 중이면 충돌이 계속 난다. **S1~S5 의 프론트 작업이 모두 `dev` 에 들어간 뒤 시작**한다. 프론트가 `dev` 직접 작업이라 이 순서가 특히 중요하다 — 진행 중인 세션과 같은 브랜치를 공유하게 된다.

```
GrindAlgorithm 프론트 디자인을 개편한다. (요건 21)

[전제] S1~S5 의 프론트 작업이 전부 dev 에 들어가 있어야 한다.
git log 로 확인하고, 안 되어 있으면 시작하지 말고 사용자에게 알려라.
FrontEnd dev 에서 직접 작업한다(브랜치 새로 파지 말 것).

[핵심 제약 — 요건서 명시]
"API 추가될 일 거의 없게" — 이번 개편에서 src/api/ 는 원칙적으로 건드리지 않는다.
새 데이터가 필요한 디자인은 채택하지 말고 기존 응답으로 표현 가능한 안으로 간다.
불가피하면 구현 대신 PROGRESS.md 에 근거와 함께 남겨라.

[범위]
- src/theme.ts 와 src/styles/ 를 축으로 토큰(색 / 타이포 / 간격 / 반경)을 먼저 정리한 뒤
  컴포넌트를 거기에 맞춘다. 페이지마다 하드코딩된 값을 뿌리지 마라.
- 대상: components/(AppLayout, Nav, TabBar, Tier, TitleBadge, JandiGrid, SubmissionsTable,
  Feedback, DecayBanner) 와 pages/ 전체.
- 다크 / 라이트 대응 여부는 현재 theme.ts 구조를 먼저 확인하고 결정해서 보고해라.

[진행 방식]
- 한 번에 전부 바꾸지 말고 토큰 → 레이아웃/Nav → 개별 페이지 순으로 커밋을 쪼개라.
  리뷰 불가능한 단일 커밋 금지.
- 각 단계마다 npm run build 가 통과해야 한다.

[하지 말 것]
- 기능 변경, 라우팅 변경 금지. 순수 표현 계층만 다룬다.
- 컴포넌트 props 를 바꿔야 하면 호출부까지 같은 커밋에서 정리한다.

[완료 기준]
- 모든 페이지가 새 토큰 체계로 렌더되고 빌드 통과.
- dev 에 커밋 후 푸시. 커밋 단위로 리뷰 가능할 것.
```

---

## 범위 밖 / 별도 처리

- **요건 1 (채점 서비스)** — 박 담당. 세션 계획에서 제외.
- **요건 10 (개발 DB 무료 서비스)** — 코드 작업이 아니라 조사. 아무 세션에서나 조사용 서브에이전트로 처리 가능.
- **요건 24 (지원 언어 목록 테이블 / Judge0 확인)** — 조사 + 소규모 작업. BACKEND_INTEGRATION.md 3.1절에 언어 코드 매핑이 이미 있으니 S3 이나 S4 에 끼워 넣어도 된다.
