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
│   ├── lib/                          # axios, 유틸 함수 등
│   ├── constants/                    # API_BASE_URL 등
│   └── types/                        # 여러 도메인에서 공유되는 전역 타입
│
├── pages/                        # 라우팅 페이지 (Next.js 또는 React Router 기준)
├── tests/
└── index.tsx
```
features/ 안에 각 도메인을 평등하게 나열.
## 각 features 에서 보충 설명
|항목|경로|설명|
|:--:|:--:|:--:|
|API 경로 상수|||
||||
||||
||||