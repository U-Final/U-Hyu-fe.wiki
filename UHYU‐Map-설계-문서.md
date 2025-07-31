
# UHYU Map 설계 철학 및 구조 문서

## 1. 관심사 분리 (Separation of Concerns)

### 1.1 UI 상태 (MapUIContext)

- 목적: 사용자 인터랙션에 대한 **즉각적인 시각적 반응** 처리
- 위치: `src/features/kakao-map/context/MapUIContext.tsx`

#### 관리 항목

| 구분         | 상태명                      | 설명                                |
|--------------|-----------------------------|-------------------------------------|
| 시각 표현    | `searchValue`               | 검색창 텍스트                       |
| 시각 표현    | `isSearchFocused`           | 검색창 포커스 여부                  |
| 시각 표현    | `showLocationMarker`        | 현재 위치 마커 표시 여부           |
| 시각 표현    | `showFilterDropdown`        | 필터 드롭다운 열림 여부            |
| 네비게이션   | `currentBottomSheetStep`    | 바텀시트 단계 (`list`, `brand`, ...) |
| 사용자 입력  | `selectedCategory`          | 선택된 카테고리                    |
| 사용자 입력  | `selectedBrand`             | 선택된 브랜드                      |
| 필터         | `activeRegionFilter`        | 활성화된 지역 필터                |
| 필터         | `activeCategoryFilter`      | 활성화된 카테고리 필터            |
| 인터랙션     | `isMapDragging`             | 지도 드래그 상태 여부             |
| 인터랙션     | `selectedMarkerId`          | 하이라이트된 마커 ID              |

#### 특징

- 클라이언트 전용 상태
- 임시성 강함 (페이지 이동 시 초기화 가능)
- 빠른 UI 반응에 최적화
- 서버와의 동기화 불필요

---

### 1.2 비즈니스 로직 상태 (MapStore)

- 목적: 도메인 중심의 **실제 데이터 처리 및 상태 관리**
- 위치: `src/features/kakao-map/store/MapStore.ts`

#### 관리 항목

| 구분        | 상태명                   | 설명                               |
|-------------|--------------------------|------------------------------------|
| 핵심 데이터 | `userLocation`           | 사용자의 GPS 위치                  |
| 핵심 데이터 | `mapCenter`              | 지도의 중심 좌표                   |
| 핵심 데이터 | `stores`                 | 매장 목록                          |
| 핵심 데이터 | `selectedStore`          | 선택된 매장 객체                   |
| 핵심 데이터 | `storeDetail`            | 매장 상세 정보                     |
| 로딩 상태   | `loading`                | API 요청 중 상태                   |
| 에러 상태   | `errors`                 | 각 요청 실패 메시지                |
| 최적화      | `lastFetchParams`        | 마지막 조회 파라미터               |
| 최적화      | `lastFetchTime`          | 마지막 요청 시간                   |

#### 주요 함수

- `getCurrentLocation()`: 위치 권한 요청 및 GPS 조회
- `setStoresFromQuery()`: React Query 결과 → 상태에 반영
- `selectStore()`: 매장 선택 및 중심 이동, 상세 정보 요청

---

## 2. 계층화 아키텍처 (Layered Architecture)

### 계층 구조

Presentation Layer (컴포넌트)
↓
Application Layer (커스텀 훅)
↓
Infrastructure Layer (API)

### 각 계층 역할

- **Presentation Layer**
  - 사용자 인터페이스
  - 훅 사용 및 이벤트 처리
- **Application Layer**
  - 상태와 비즈니스 로직 조합
  - 커스텀 훅
- **Infrastructure Layer**
  - API 호출
  - axios 래핑 및 유효성 검증

---

## 3. 기능 기반 디렉토리 구조 (Feature-Based Structure)

### 디렉토리 구조 예시

```text
kakao-map/
├── api/
├── hooks/
├── store/
├── context/
├── components/
├── constants/
└── types/
```

### 폴더별 역할

| 폴더        | 역할 설명                                   |
|-------------|---------------------------------------------|
| `api/`      | 외부 API 호출 및 통신 처리                   |
| `hooks/`    | 비즈니스 로직 및 상태 조합 훅                |
| `store/`    | Zustand 상태 정의 및 비즈니스 상태 관리       |
| `context/`  | UI 상태 (React Context)                      |
| `components/`| UI 컴포넌트 분리 (marker, search 등)         |
| `constants/`| 상수값 정의                                   |
| `types/`    | 공통 타입 정의                                |

---

## 4. 실제 흐름 예시

### 4.1 매장 선택 시

1. **UI 상태**
   - `setSelectedMarker(storeId)`
   - `setBottomSheetStep('detail')`

2. **비즈니스 로직**
   - `selectStore(store)`
   - `setMapCenter(store.location)`
   - `fetchStoreDetail(store.id)`

---

### 4.2 검색 시

1. **UI 상태**
   - `setSearchValue(keyword)`
   - `setSearchFocused(true)`

2. **비즈니스 로직**
   - `validateKeyword(keyword)`
   - `callKakaoAPI(keyword, location)`
   - `cacheSearchResults(results)`
   - `updateSearchHistory(keyword)`

---

## 5. 의존성 방향 원칙

### 올바른 의존성 방향

Component → Hook → Store/API → External Service

### 피해야 할 잘못된 예시

- 컴포넌트에서 직접 API 호출
- API 내부에서 UI 상태 참조

---

## 6. 설계 분리의 장점 요약

| 항목             | 설명                                                        |
|------------------|-------------------------------------------------------------|
| 유지보수성        | 관심사 분리로 수정 범위가 명확함                             |
| 테스트 용이성     | UI/로직 분리로 각각 독립적인 테스트 가능                     |
| 협업 효율성       | 디자이너/개발자 역할 분리가 쉬움                              |
| 리팩토링 안정성   | 로직 변경 시 UI 영향 최소화 가능                              |

---
