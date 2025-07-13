# 폴더 구조
```
src/
├── features/                     # 도메인(기능)별 핵심 비즈니스 로직
│   ├── user/                         # 사용자 관련 기능
│   │   ├── api/
│   │   │   ├── userApi.ts
│   │   │   ├── types.ts
│   │   │   └── endpoints.ts      # API 경로 상수 정의 (ex. USER_API = "/api/user")
│   │   ├── hooks/
│   │   │   ├── useUserQuery.ts
│   │   │   └── useUserMutation.ts
│   │   ├── components/
│   │   └── index.ts
│   │
│   ├── auth/                         # 인증 (OAuth, JWT)
│   │
│   ├── map/                          # 지도 도메인
│   │
│   ├── store/                        # 제휴 매장/스토어 도메인
│   │
│   ├── footprint/                    # 사용자 발자국 도메인
│   │
│   ├── mymap/                        # 개인 지도 도메인
│   │
│   ├── recommendation/              # 추천 알고리즘 도메인
│   │
│   └── admin/                        # 관리자/통계 도메인
│
├── shared/                       # 프로젝트 전역 공유 리소스
│   ├── components/                   # 버튼, 카드 등 공통 UI 컴포넌트
│   ├── hooks/                        # 전역 커스텀 훅
│   ├── store/                        # 전역 상태관리 (예: 로그인 상태, 모달 등)
│   ├── client                        # axios, query client, intercept 유틸 함수 등
│   ├── constants/                    # API_BASE_URL 등
│   └── types/                        # 여러 도메인에서 공유되는 전역 타입
│
├── pages/                        # 라우팅 페이지 (Next.js 또는 React Router 기준)
├── tests/
└── index.tsx
```
features/ 안에 각 도메인을 평등하게 나열.

## features 에서 보충 설명
features/ 각 폴더는 하나의 도메인(기능 단위)을 기준으로 구성되며,다음과 같은 하위 구조를 포함할 수 있습니다. <br/>
그리고 최상위 `index.ts`에서 배럴 익스포트(barrel export)를 통해 외부에 노출합니다.

## 예시 구조
```
features/xxx/
├── api/                  # API 요청 관련
│   ├── endpoints.ts      # API 경로 상수 정의
│   └── index.ts          # Axios 기반 요청 함수 정의
├── hooks/                # TanStack Query 기반의 쿼리/변이 훅
├── components/           # 해당 도메인에서 사용하는 UI 컴포넌트
├── store/                # 상태 관리 (Zustand 등)
├── types/
└── index.ts              # ✅ 상위 디렉토리에서 barrel export 관리
```

|항목|경로|설명|
|:--|:--|:--|
|API 경로 상수|`api/endpoints.ts`|API URL들을 상수로 관리|
|Axios 요청 함수|`api/index.ts`|실제 HTTP 요청 함수 정의|
|Query/Mutation 훅|`hooks/`|TanStack Query 기반 비동기 훅|
|도메인 전용 타입|`type/`|각 도메인에서만 사용하는 타입 정의|
|상태 관리|`store/`|도메인 또는 전역 상태관리 (Zustand 등)|
|UI 컴포넌트|`components/`|그 도메인에서만 쓰이는 뷰 컴포넌트|
|배럴 익스포트|`index.ts`|위 모든 모듈을 export 해주는 진입점 ex. `export * from ./api`|