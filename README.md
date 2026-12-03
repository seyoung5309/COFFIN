# ☕ COFFIN (커핀)

> 더 건강하고 합리적인 카페인 선택을 위한 플랫폼

여러 프랜차이즈 커피의 **카페인 함량·가격·영양 성분을 한곳에서 비교**하고, **지도에서 주변 카페를 찾아볼 수 있는** 웹 서비스입니다.

- **기간**: 2026.03.31 ~ 2026.11.18
- **대상**: 카페인을 자주 섭취하는 학생·직장인, 카페인 섭취를 조절하려는 사용자

<br>

## 목차

1. [기획 배경](#기획-배경)
2. [기술 스택](#기술-스택)
3. [페이지 구성](#페이지-구성)
4. [요구사항 구현 현황](#요구사항-구현-현황)
5. [시작하기](#시작하기)
6. [배포](#배포)
7. [프로젝트 구조](#프로젝트-구조)
8. [데이터베이스](#데이터베이스)
9. [알려진 제한 사항 · 향후 과제](#알려진-제한-사항--향후-과제)

<br>

## 기획 배경

프랜차이즈마다 자사 사이트에서 메뉴 정보를 제공하지만, 카페인 함량이나 영양 성분을 확인하려면 여러 단계를 거쳐야 하고 브랜드마다 UI도 달라 **비교가 번거롭습니다.**

COFFIN은 다음과 같은 경험을 목표로 합니다.

- 여러 브랜드의 카페인·가격·성분 정보를 **한 화면에서 비교**
- 커피를 고르기 전에 **카페인 과다 섭취에 대한 경각심**을 갖도록 정보 제공
- 지도 기반 카페 검색과 리뷰로 **동네 자영업 카페 홍보 효과**

<br>

## 기술 스택

| 구분 | 기획 단계 | **실제 적용** |
| --- | --- | --- |
| 프론트엔드 | React + CSS | **React 19 + Vite 8**, 순수 CSS (페이지·컴포넌트별 분리) |
| 라우팅 | - | React Router v7 (`BrowserRouter`) |
| 백엔드 / DB | Supabase | **Supabase** (PostgreSQL, Auth, Storage, RPC) |
| 지도 API | 미정 | **Kakao Maps JavaScript SDK** + **Kakao Local REST API** |
| UI 라이브러리 | - | Swiper (배너 슬라이더), Pretendard (폰트) |
| 배포 | Vercel(정적) + Render(동적) | **Docker 멀티스테이지 빌드 + Nginx** (Railway 배포 구성) |
| 협업 | VS Code, GitHub | VS Code, GitHub (PR 기반 협업) |

> 별도의 백엔드 서버 없이 프론트엔드가 Supabase에 직접 질의하는 구조라서, 배포 대상은 정적 프론트엔드 하나입니다.

<br>

## 페이지 구성

| 경로 | 페이지 | 주요 내용 |
| --- | --- | --- |
| `/` | 메인 | 자동 전환 배너 · 오늘의 추천 커피(랜덤 10개) · 당 땡길 때 커피 모음(당류 높은 순) · 서비스 소개 · 서비스 바로가기 |
| `/caffeine-chart` | 카페인 차트 | Supabase에 등록된 전체 음료 목록 |
| `/cafe-details?q=검색어` | 커피 검색 결과 | 상단 검색창에서 입력한 키워드로 커피 이름 검색 |
| `/coffee/:id` | 커피 상세 | 이미지, 브랜드, 가격, 카페인, 소개, 영양 정보(당류·포화지방·나트륨·단백질), 연관 커피 |
| `/map` | 카페 지도 | 카카오 지도, 카페 키워드 검색, 검색 결과 마커 표시, 접이식 결과 패널 |
| `/promotion` | 프로모션 | 카테고리 탭(전체/이벤트/신메뉴/신규오픈), 마감임박·SNS 이벤트 슬라이더, 프로모션 등록 안내 |
| `/promotion/register` | 프로모션 등록 | 준비 중 화면 |
| `*` | 404 | 준비 중 화면 ("페이지를 찾을 수 없어요") |

**공통 레이아웃**
- **Header**: 로고, 메뉴(홈·지도·프로모션·카페인 차트), 커피 검색창, 프로필 아이콘. 현재 메뉴가 강조됩니다.
- **Footer**: 서비스 링크, SNS 링크, 회사 정보
- **반응형**: 1400 / 1100 / 900 / 700 / 480px 기준 미디어 쿼리 적용

<br>

## 요구사항 구현 현황

요구사항 정의서 항목별로 실제 코드 상태를 대조한 결과입니다.

| 표시 | 의미 |
| :---: | --- |
| ✅ | 화면까지 구현 완료 |
| 🟡 | 일부 구현 (아래 비고 참고) |
| 🔧 | Supabase 서비스 함수(`src/services`)만 있고 화면 연결 전 |
| ⬜ | 미구현 |

### 회원 관리

| ID | 요구 사항 | 우선순위 | 상태 | 비고 |
| --- | --- | :---: | :---: | --- |
| UD-001 | 이메일/비밀번호 회원가입 | 중 | 🔧 | `signUp`, `checkEmail` |
| UD-002 | 닉네임 설정·중복 확인 | 중 | 🔧 | `checkNickname`, `updateNickname` |
| UD-003 | 로그인/로그아웃 | 중 | 🔧 | `signIn`, `signOut`, `getUser`. 로그인 화면 없음 |
| UD-004 | 프로필 사진 등록·수정 | 하 | 🔧 | `updateProfileImg`, `deleteProfileImg` (Supabase Storage) |
| UD-005 | 회원 탈퇴 | 중 | 🔧 | `deleteAccount` |

### 메인 페이지

| ID | 요구 사항 | 우선순위 | 상태 | 비고 |
| --- | --- | :---: | :---: | --- |
| ID-001 | 커피 검색 바 → 목록 연결 | 상 | ✅ | 헤더 검색창에서 `/cafe-details?q=`로 이동 |
| ID-002 | 프로모션 미리보기 → 프로모션 페이지 | 상 | 🟡 | 자동 전환 배너로 프로모션·지도·카페인 차트에 연결. 프로모션 내용 미리보기는 없음 |
| ID-003 | 웹사이트 소개 문구 | 하 | ✅ | `About_Page` 섹션 |
| ID-004 | 엔드 카드 (서비스·개발자·디자이너 소개) | 하 | 🟡 | 서비스 소개와 Footer는 있음. 개발자·디자이너 소개는 없음 |

### 커피 조회

| ID | 요구 사항 | 우선순위 | 상태 | 비고 |
| --- | --- | :---: | :---: | --- |
| CD-001 | 커피 목록 | 상 | ✅ | `/caffeine-chart`에 전체 목록 표시 |
| CD-002 | 키워드 검색 | 중 | ✅ | 커피 **이름** 부분 일치 검색. 브랜드명으로는 검색되지 않음 |
| CD-003 | 카테고리 분류 | 중 | ⬜ | DB에 `category`, `coffee_category` 테이블 있음. 연관 커피 추천에만 사용 |
| CD-004 | 정렬 (가나다·카페인 오름/내림차순) | 하 | 🔧 | `getSortedCoffee`가 카페인·가격·이름·최신·인기순을 지원. 정렬 UI 없음 |
| CD-005 | 리뷰 작성 (로그인/익명) | 하 | ⬜ | |

### 커피 세부사항 · 리뷰

| ID | 요구 사항 | 우선순위 | 상태 | 비고 |
| --- | --- | :---: | :---: | --- |
| DD-001 | 커피 소개 (사진, 카페인, 판매 프랜차이즈) | 상 | ✅ | 가격·소개·영양 정보와 **연관 커피 추천**(같은 카테고리 → 이름 키워드 순)까지 표시 |
| DD-002 | 프랜차이즈 연결 | 상 | 🟡 | "○○ 메뉴 더 보기" 버튼이 `/caffeine-chart?franchise=id`로 이동하지만 프랜차이즈 필터가 아직 적용되지 않음. 외부 프랜차이즈 사이트 링크도 없음 |
| DD-003 | 즐겨찾기 | 하 | ⬜ | DB에 `user_like_coffee` 테이블 있음 (인기순 집계에 사용) |
| DD-004 | 커피 리뷰 (로그인/익명) | 중 | 🔧 | `getCoffeeDetail`이 댓글을 최신순으로 불러오지만 화면에 표시하지 않음. 작성 기능 없음 |
| DD-005 | 리뷰 좋아요 | 하 | 🔧 | 댓글별 좋아요 수(`likeCount`) 집계만 있음 |
| DD-006 | 리뷰 신고 | 하 | ⬜ | |

### 프로모션

| ID | 요구 사항 | 우선순위 | 상태 | 비고 |
| --- | --- | :---: | :---: | --- |
| PD-001 | 커피 제조·카페인 효과/부작용 소개 | 하 | ⬜ | |
| PD-002 | 카페 사장님 프로모션 등록 | 하 | ⬜ | 등록 버튼은 "준비 중" 페이지로 연결. 프로모션 목록 UI는 완성됐고 데이터는 코드에 고정된 예시 |

### 확장 1 · 카페 지도

| ID | 요구 사항 | 우선순위 | 상태 | 비고 |
| --- | --- | :---: | :---: | --- |
| MD-001 | 지도 불러오기 | 상 | ✅ | Kakao Maps SDK. 초기 위치는 한양대 ERICA 인근 |
| MD-002 | 카페 검색 | 상 | ✅ | Kakao Local API 카페 카테고리(`CE7`) 키워드 검색, 최대 15개 |
| MD-003 | 마커 표시 + 카페 리뷰 | 상 | 🟡 | 검색 결과를 마커로 표시하고 지도 범위를 자동 조정. 마커 클릭 상세와 리뷰 작성은 없음 |

### 확장 2 · 커피 취향 테스트

| ID | 요구 사항 | 우선순위 | 상태 | 비고 |
| --- | --- | :---: | :---: | --- |
| TD-001 | 문항 선택 → 취향 결과 | 상 | ⬜ | |

### 기획서 기타 항목

| 항목 | 상태 | 비고 |
| --- | :---: | --- |
| 라이트/다크 모드 | ⬜ | 라이트 모드만 있음 |
| 모바일 햄버거 메뉴 | ⬜ | 대신 화면 폭에 따라 메뉴 글자·간격을 줄이는 반응형 상단 바 적용 |
| 커피 목록 필터 (브랜드·카페인·가격) | 🔧 | `getCoffeeByFranchise`, `getSortedCoffee` 함수만 있음 |
| 관리자 데이터 수정 기능 | ⬜ | 데이터는 SQL로 직접 입력 (예: `src/assets/coffee/twosome/twosome.sql`) |

<br>

## 시작하기

### 요구 환경
- Node.js **20.19 이상 또는 22.12 이상** (Vite 8 요구사항)
- Supabase 프로젝트, Kakao Developers 앱

### 설치 및 실행

```bash
git clone https://github.com/seyoung5309/COFFIN.git
cd COFFIN
npm install
cp .env.example .env.local   # 값 채우기
npm run dev                  # http://localhost:5173
```

### 환경 변수

| 변수 | 설명 | 사용 위치 |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | Supabase 프로젝트 URL | `src/lib/supabaseClient.js` |
| `VITE_SUPABASE_PUBLIC_KEY` | Supabase anon(public) 키 | `src/lib/supabaseClient.js` |
| `VITE_KAKAO_JS_KEY` | 카카오 JavaScript 키 (지도 SDK) | `src/lib/kakaoMap.js` |
| `VITE_KAKAO_REST_API_KEY` | 카카오 REST API 키 (장소 검색) | `src/services/kakaoService.js` |

> 카카오 지도를 쓰려면 Kakao Developers → 앱 설정 → **플랫폼 → Web 사이트 도메인**에 실행 주소(예: `http://localhost:5173`)를 등록해야 합니다.

### 스크립트

| 명령 | 설명 |
| --- | --- |
| `npm run dev` | 개발 서버 실행 |
| `npm run build` | 프로덕션 빌드 (`dist/`) |
| `npm run preview` | 빌드 결과 미리보기 |
| `npm run lint` | ESLint 검사 |

<br>

## 배포

**Docker 멀티스테이지 빌드 → Nginx 정적 서빙** 방식이며, Railway 배포 기준으로 구성되어 있습니다.

```
[node:22-alpine]  npm ci → npm run build (VITE_* 값을 빌드 시점에 주입)
        ↓ dist/
[nginx:alpine]    $PORT로 listen, SPA fallback, 정적 파일 캐싱, gzip
```

### Railway 배포 절차
1. Railway에서 **Deploy from GitHub repo**로 이 저장소를 선택합니다. 루트의 `Dockerfile`이 자동으로 감지됩니다.
2. **Variables**에 위 환경 변수 4개를 등록합니다.
   - Vite 환경 변수는 **빌드할 때 번들에 포함**됩니다. 값을 바꾼 뒤에는 반드시 다시 배포하세요.
3. **Settings → Networking → Generate Domain**으로 도메인을 발급합니다.
4. 발급받은 도메인을 **Kakao Developers의 Web 사이트 도메인**에 추가합니다.

### 로컬에서 배포 이미지 확인
```bash
docker build -t coffin-web \
  --build-arg VITE_SUPABASE_URL=... \
  --build-arg VITE_SUPABASE_PUBLIC_KEY=... \
  --build-arg VITE_KAKAO_JS_KEY=... \
  --build-arg VITE_KAKAO_REST_API_KEY=... .
docker run -p 8080:80 coffin-web   # http://localhost:8080
```

<br>

## 프로젝트 구조

```
COFFIN/
├── Dockerfile                 # 빌드(Node) + 서빙(Nginx) 멀티스테이지
├── nginx/
│   └── default.conf.template  # $PORT, SPA fallback, 캐시 설정
├── public/
└── src/
    ├── App.jsx                # 라우트 정의
    ├── main.jsx
    ├── pages/                 # 라우팅되는 페이지 · 메인 페이지 섹션
    │   ├── Index.jsx          #   메인 (아래 섹션들을 조합)
    │   ├── Caffeine_chart.jsx #   └ 오늘의 추천 커피
    │   ├── Coffee_Collection.jsx # └ 당 땡길 때 커피 모음
    │   ├── About_Page.jsx     #   └ 서비스 소개
    │   ├── Quick_Link.jsx     #   └ 서비스 바로가기
    │   ├── Cafe_Details.jsx   #   카페인 차트 / 검색 결과
    │   ├── Coffee_Detail.jsx  #   커피 상세
    │   ├── Map.jsx            #   카페 지도
    │   ├── Promotion.jsx      #   프로모션
    │   └── Coming_Soon.jsx    #   준비 중 / 404
    ├── components/            # 재사용 UI (Header, Footer, 카드, 슬라이더 등)
    ├── services/              # 데이터 접근 함수 (*.md에 사용 예시)
    │   ├── authService.js     #   회원가입·로그인·프로필
    │   ├── chartService.js    #   목록·검색·정렬·추천
    │   ├── coffeeService.js   #   상세·연관 커피
    │   └── kakaoService.js    #   카카오 장소 검색
    ├── lib/
    │   ├── supabaseClient.js  # Supabase 클라이언트 초기화
    │   └── kakaoMap.js        # 카카오맵 SDK 1회 로드
    ├── styles/                # 페이지·컴포넌트별 CSS
    └── assets/                # 이미지, 로고, 데이터 입력용 SQL
```

<br>

## 데이터베이스

Supabase(PostgreSQL)를 사용하며, 코드에서 참조하는 주요 테이블은 다음과 같습니다.

| 테이블 / 함수 | 용도 |
| --- | --- |
| `franchise` | 프랜차이즈 브랜드 |
| `coffee` | 음료 정보 (이름, 가격, 소개, 카페인, 당류, 포화지방, 나트륨, 단백질, 이미지, `franchise_id`) |
| `category`, `coffee_category` | 음료 카테고리 및 음료-카테고리 매핑 |
| `profile` | 사용자 닉네임, 프로필 이미지 |
| `comment`, `comment_like` | 커피 리뷰와 리뷰 좋아요 |
| `user_like_coffee` | 커피 즐겨찾기 |
| `get_random_coffee(row_limit)` | 랜덤 추천 커피 RPC |

<br>

## 알려진 제한 사항 · 향후 과제

**우선 연결할 항목** (백엔드 함수가 이미 있음)
- [ ] 로그인 / 회원가입 / 프로필 화면 (UD-001~005)
- [ ] 커피 상세의 리뷰 목록 표시와 작성 (DD-004, DD-005)
- [ ] 카페인 차트 정렬 UI, 프랜차이즈 필터 (`?franchise=` 파라미터 처리)

**신규 구현**
- [ ] 카테고리 분류, 즐겨찾기, 리뷰 신고
- [ ] 커피 소개 페이지 (제조 과정, 카페인 효과·부작용)
- [ ] 프로모션 등록과 DB 연동
- [ ] 지도 마커 클릭 상세, 카페 리뷰
- [ ] 커피 취향 테스트
- [ ] 다크 모드

**현재 임시 데이터로 표시되는 부분**
- 프로모션 이벤트 목록, 지도 패널 공지 배너
- 카페 카드의 별점·리뷰 수·영업시간·편의시설 (카카오 API가 제공하지 않는 정보)
- Footer의 회사 정보와 일부 링크

**참고**
- 카카오 REST API 키를 브라우저에서 직접 호출하므로 빌드 결과물에 키가 노출됩니다. 운영 환경에서는 Supabase Edge Function 같은 서버 측 프록시를 거치도록 바꾸는 것을 권장합니다.
- 메인 JS 번들이 약 590KB입니다. 페이지별 `React.lazy()` 코드 분할로 줄일 수 있습니다.
