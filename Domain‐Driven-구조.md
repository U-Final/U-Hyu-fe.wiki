```
src/
├── api/
│   ├── client/
│   │   ├── index.js              # 통합 axios 클라이언트
│   │   ├── interceptors.js       # JWT 갱신, 에러 처리
│   │   └── config.js             # 환경별 설정
│   ├── domains/
│   │   ├── auth/
│   │   │   ├── api.js           # 카카오 OAuth, JWT 관리
│   │   │   ├── types.js         # 인증 관련 타입
│   │   │   └── endpoints.js     # 인증 엔드포인트
│   │   ├── map/
│   │   │   ├── api.js           # 지도 데이터, 마커 관리
│   │   │   ├── types.js         # 지도 상태, 마커 타입
│   │   │   └── transformers.js  # 네이버 지도 API 변환
│   │   ├── store/
│   │   │   ├── api.js           # 매장 CRUD, 검색
│   │   │   ├── types.js         # 매장, 카테고리 타입
│   │   │   └── transformers.js  # PostGIS 좌표 변환
│   │   ├── user/
│   │   │   ├── api.js           # 사용자 관리, 선호도
│   │   │   ├── types.js         # 사용자 프로필 타입
│   │   │   └── transformers.js  # 사용자 데이터 변환
│   │   ├── footprint/
│   │   │   ├── api.js           # 사용자 발자국 관리
│   │   │   ├── types.js         # 발자국 마커 타입
│   │   │   └── transformers.js  # 익명화 처리
│   │   ├── mymap/
│   │   │   ├── api.js           # 개인 지도 큐레이션
│   │   │   ├── types.js         # 폴더, 테마 타입
│   │   │   └── transformers.js  # 공유 링크 변환
│   │   ├── recommendation/
│   │   │   ├── api.js           # 추천 결과 조회
│   │   │   ├── types.js         # 추천 알고리즘 타입
│   │   │   └── transformers.js  # 추천 스코어 변환
│   │   └── admin/
│   │       ├── api.js           # 관리자 통계, 대시보드
│   │       ├── types.js         # 통계 데이터 타입
│   │       └── transformers.js  # 차트 데이터 변환
│   └── shared/
│       ├── types.js             # 공통 타입 정의
│       └── utils.js             # 공통 유틸리티
├── hooks/
│   ├── api/
│   │   ├── auth/
│   │   │   ├── useAuthQueries.js
│   │   │   └── useAuthMutations.js
│   │   ├── map/
│   │   │   ├── useMapQueries.js    # 지도 데이터 쿼리
│   │   │   ├── useMapMutations.js  # 마커 상태 변경
│   │   │   └── useMapState.js      # 지도 상태 관리
│   │   ├── store/
│   │   │   ├── useStoreQueries.js  # 매장 검색, 필터링
│   │   │   └── useStoreMutations.js # 즐겨찾기 관리
│   │   ├── footprint/
│   │   │   ├── useFootprintQueries.js # 발자국 조회
│   │   │   └── useFootprintMutations.js # 발자국 생성
│   │   ├── mymap/
│   │   │   ├── useMyMapQueries.js   # 개인 지도 조회
│   │   │   └── useMyMapMutations.js # 큐레이션 관리
│   │   └── recommendation/
│   │       └── useRecommendationQueries.js # 추천 데이터
│   └── shared/
│       ├── useGeolocation.js    # GPS 위치 훅
│       ├── useDebounce.js       # 검색 디바운스
│       ├── useIntersectionObserver.js # 마커 최적화
│       └── useOptimisticUpdate.js # 낙관적 업데이트
└── stores/
    ├── authStore.js             # 인증 상태
    ├── mapStore.js              # 지도 상태 (확대/축소, 중심점)
    ├── filterStore.js           # 필터링 상태
    ├── userStore.js             # 사용자 프로필
    └── globalStore.js           # 전역 상태
```