> 핵심 철학: 타입 안전성 + 일관성 + 개발 효율성

## 🔥 개발 워크플로우

### 1️⃣ 기획 단계

```
API 스펙 확정 → endpoints.ts + types.ts 작성
```

### 2️⃣ 개발 단계

```
mockData.ts 작성 → API 함수 구현 (목데이터) → 훅 작성 → 컴포넌트 개발
```

### 3️⃣ 통합 단계

```
백엔드 준비 완료 → VITE_USE_MOCK_DATA=false → 실제 API 연동 테스트
```

## 📁 디렉토리 구조 (한눈에 보기)

```
src/features/{feature-name}/
├── api/
│   ├── endpoints.ts      # 🎯 API 경로 중앙 관리
│   ├── types.ts          # 🔒 타입 안전성 보장
│   ├── {feature}Api.ts   # ⚡ 실제 API 로직
│   └── mockData.ts       # 🧪 개발용 가짜 데이터
├── components/           # 🎨 UI 컴포넌트
├── hooks/               # 🎣 React Query 훅
└── store/               # 📦 상태 관리
```

---

## 🎯 1단계: 엔드포인트 정의하기

**목적**: API 경로를 한 곳에서 관리하여 오타 방지 + 리팩토링 용이성

```tsx
// endpoints.ts
export const USER_ENDPOINTS = {
  /** 사용자 목록 조회 */
  GET_USERS: '/api/users',
  /** 사용자 상세 조회 */
  GET_USER_DETAIL: '/api/users', // /{id} 는 함수에서 동적 처리
  /** 사용자 생성 */
  CREATE_USER: '/api/users',
  /** 사용자 수정 */
  UPDATE_USER: '/api/users', // /{id}
} as const;

export type UserEndpoint = (typeof USER_ENDPOINTS)[keyof typeof USER_ENDPOINTS];

```

**💡 핵심 포인트:**

- `as const`: TypeScript 타입 추론 강화
- JSDoc 주석: 팀원들이 바로 이해 가능
- 동적 파라미터(`{id}`)는 API 함수에서 처리

---

## 🔒 2단계: 타입 정의하기

**목적**: 컴파일 타임에 에러 잡기 + API 스펙 문서화

```tsx
// types.ts

// 🌟 공통 응답 구조 (모든 API가 이 형태)
export interface BaseResponse<T> {
  statusCode: number;
  message: string;
  data: T;
}

// 📥 요청 타입들
export interface CreateUserParams {
  name: string;
  email: string;
  role: 'USER' | 'ADMIN';
}

export interface GetUsersParams {
  page?: number;
  limit?: number;
  search?: string;
}

// 📤 응답 데이터 타입들
export interface User {
  id: number;
  name: string;
  email: string;
  role: string;
  createdAt: string;
  isActive: boolean;
}

export interface UserDetail extends User {
  profile: {
    bio: string;
    avatar: string;
  };
  lastLoginAt: string;
}

// 🎯 최종 API 응답 타입들
export type UserResponse = BaseResponse<User>;
export type UserListResponse = BaseResponse<User[]>;
export type UserDetailResponse = BaseResponse<UserDetail>;

```

**💡 핵심 포인트:**

- 요청/응답 분리: `Params` vs `Response`
- 확장성: `extends`로 공통 필드 재사용
- 유니온 타입: `'USER' | 'ADMIN'` 처럼 제한된 값

---

## ⚡ 3단계: API 함수 구현하기

**목적**: 재사용 가능하고 테스트하기 쉬운 API 레이어

```tsx
// userApi.ts
import { client } from '@/lib/axiosClient';
import { USER_ENDPOINTS } from './endpoints';
import type {
  CreateUserParams,
  GetUsersParams,
  UserResponse,
  UserListResponse,
  UserDetailResponse,
} from './types';
import { createMockUserResponse, MOCK_USERS } from './mockData';

// 🧪 개발 환경에서만 목데이터 사용
const USE_MOCK = import.meta.env.MODE === 'development' &&
                 import.meta.env.VITE_USE_MOCK_DATA === 'true';

export const userApi = {
  /**
   * 사용자 목록 조회
   * GET /api/users?page=1&limit=10&search=홍길동
   */
  getUsers: async (params: GetUsersParams = {}): Promise<UserListResponse> => {
    if (USE_MOCK) {
      // 🧪 목데이터 시뮬레이션 (검색, 페이징 포함)
      await new Promise(resolve => setTimeout(resolve, 300)); // 네트워크 지연 시뮬레이션

      let filteredUsers = MOCK_USERS;
      if (params.search) {
        filteredUsers = MOCK_USERS.filter(user =>
          user.name.includes(params.search!)
        );
      }

      const start = ((params.page || 1) - 1) * (params.limit || 10);
      const end = start + (params.limit || 10);

      return {
        statusCode: 200,
        message: '사용자 목록을 성공적으로 조회했습니다.',
        data: filteredUsers.slice(start, end),
      };
    }

    // 🚀 실제 API 호출
    const response = await client.get<UserListResponse>(
      USER_ENDPOINTS.GET_USERS,
      { params }
    );
    return response.data;
  },

  /**
   * 사용자 상세 조회
   * GET /api/users/123
   */
  getUserDetail: async (userId: number): Promise<UserDetailResponse> => {
    if (USE_MOCK) {
      await new Promise(resolve => setTimeout(resolve, 200));
      return createMockUserResponse(userId);
    }

    const url = `${USER_ENDPOINTS.GET_USER_DETAIL}/${userId}`;
    const response = await client.get<UserDetailResponse>(url);
    return response.data;
  },

  /**
   * 사용자 생성
   * POST /api/users
   */
  createUser: async (userData: CreateUserParams): Promise<UserResponse> => {
    if (USE_MOCK) {
      await new Promise(resolve => setTimeout(resolve, 500));
      return {
        statusCode: 201,
        message: '사용자가 성공적으로 생성되었습니다.',
        data: {
          id: Date.now(),
          ...userData,
          createdAt: new Date().toISOString(),
          isActive: true,
        },
      };
    }

    const response = await client.post<UserResponse>(
      USER_ENDPOINTS.CREATE_USER,
      userData
    );
    return response.data;
  },
};

```

**💡 핵심 포인트:**

- **목데이터 우선**: 개발 초기에 프론트엔드 작업 병렬 진행
- **네트워크 시뮬레이션**: `setTimeout`으로 실제 환경과 유사하게
- **URL 동적 생성**: 템플릿 리터럴로 깔끔하게

---

## 🧪 4단계: 목데이터 만들기

**목적**: 백엔드 개발과 독립적으로 프론트엔드 개발 진행

```tsx
// mockData.ts
import type { User, UserDetail, UserDetailResponse } from './types';

export const MOCK_USERS: User[] = [
  {
    id: 1,
    name: '김개발',
    email: 'dev.kim@uhyu.com',
    role: 'ADMIN',
    createdAt: '2024-01-15T09:00:00Z',
    isActive: true,
  },
  {
    id: 2,
    name: '이디자인',
    email: 'design.lee@uhyu.com',
    role: 'USER',
    createdAt: '2024-02-20T14:30:00Z',
    isActive: true,
  },
  // ... 더 많은 현실적인 데이터
];

export const createMockUserResponse = (userId: number): UserDetailResponse => {
  const user = MOCK_USERS.find(u => u.id === userId);

  if (!user) {
    return {
      statusCode: 404,
      message: '사용자를 찾을 수 없습니다.',
      data: null as any,
    };
  }

  const userDetail: UserDetail = {
    ...user,
    profile: {
      bio: `안녕하세요, ${user.name}입니다.`,
      avatar: `https://api.dicebear.com/7.x/avataaars/svg?seed=${user.name}`,
    },
    lastLoginAt: '2024-07-17T10:30:00Z',
  };

  return {
    statusCode: 200,
    message: '사용자 상세 정보를 성공적으로 조회했습니다.',
    data: userDetail,
  };
};

```

**💡 핵심 포인트:**

- **현실적인 데이터**: 실제 사용 시나리오 반영
- **에러 케이스**: 404, 500 등도 시뮬레이션
- **동적 생성**: 함수로 만들어서 상황별 대응

---

## 🎣 5단계: React Query 훅 만들기

**목적**: 컴포넌트에서 간단하게 사용할 수 있는 인터페이스

```tsx
// hooks/useUserQueries.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { userApi } from '../api/userApi';
import type { CreateUserParams, GetUsersParams } from '../api/types';

// 🔑 쿼리 키 상수화 (캐시 관리 용이)
export const USER_QUERY_KEYS = {
  all: ['users'] as const,
  lists: () => [...USER_QUERY_KEYS.all, 'list'] as const,
  list: (params: GetUsersParams) => [...USER_QUERY_KEYS.lists(), params] as const,
  details: () => [...USER_QUERY_KEYS.all, 'detail'] as const,
  detail: (id: number) => [...USER_QUERY_KEYS.details(), id] as const,
};

// 📋 사용자 목록 조회
export const useUsers = (params: GetUsersParams = {}) => {
  return useQuery({
    queryKey: USER_QUERY_KEYS.list(params),
    queryFn: () => userApi.getUsers(params),
    staleTime: 5 * 60 * 1000, // 5분간 신선함 유지
  });
};

// 👤 사용자 상세 조회
export const useUser = (userId: number) => {
  return useQuery({
    queryKey: USER_QUERY_KEYS.detail(userId),
    queryFn: () => userApi.getUserDetail(userId),
    enabled: !!userId, // userId가 있을 때만 실행
  });
};

// ➕ 사용자 생성
export const useCreateUser = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (userData: CreateUserParams) => userApi.createUser(userData),
    onSuccess: () => {
      // 🔄 생성 성공 시 목록 캐시 무효화 (자동 리페치)
      queryClient.invalidateQueries({
        queryKey: USER_QUERY_KEYS.lists(),
      });
    },
  });
};

```

---

## 🎨 6단계: 컴포넌트에서 사용하기

```tsx
// components/UserList.tsx
import React from 'react';
import { useUsers, useCreateUser } from '../hooks/useUserQueries';

const UserList: React.FC = () => {
  const { data, isLoading, error } = useUsers({ page: 1, limit: 10 });
  const createUserMutation = useCreateUser();

  const handleCreateUser = () => {
    createUserMutation.mutate({
      name: '새로운 사용자',
      email: 'new@example.com',
      role: 'USER',
    });
  };

  if (isLoading) return <div className="loading">로딩 중...</div>;
  if (error) return <div className="error">에러가 발생했습니다.</div>;

  return (
    <div>
      <button onClick={handleCreateUser} disabled={createUserMutation.isPending}>
        {createUserMutation.isPending ? '생성 중...' : '사용자 추가'}
      </button>

      <div className="user-list">
        {data?.data.map(user => (
          <div key={user.id} className="user-card">
            <h3>{user.name}</h3>
            <p>{user.email}</p>
            <span className={`role ${user.role.toLowerCase()}`}>
              {user.role}
            </span>
          </div>
        ))}
      </div>
    </div>
  );
};
```

---

## ⚙️ 환경 설정

```bash
# .env.development
VITE_USE_MOCK_DATA=true
VITE_API_BASE_URL=http://localhost:8080

# .env.production
VITE_USE_MOCK_DATA=false
VITE_API_BASE_URL=https://api.uhyu.com

```

---

---

## ✅ 체크리스트

### 코드 리뷰 시 확인사항

- [ ]  **타입 안전성**: 모든 API 함수에 정확한 타입 지정
- [ ]  **에러 처리**: try-catch 또는 적절한 에러 핸들링
- [ ]  **목데이터**: 현실적이고 다양한 시나리오 커버
- [ ]  **쿼리 키**: 일관성 있는 키 구조
- [ ]  **캐시 전략**: invalidation 로직 적절히 구현
- [ ]  **JSDoc**: API 함수에 명확한 설명

### 성능 최적화

- [ ]  **staleTime**: 적절한 캐시 유지 시간 설정
- [ ]  **enabled**: 불필요한 요청 방지
- [ ]  **select**: 필요한 데이터만 추출
- [ ]  **keepPreviousData**: 페이지네이션에서 깜빡임 방지

---

## 🚨 자주하는 실수들

### ❌ 피해야 할 것들

```tsx
// 타입 없는 API
const getData = async () => {
  return fetch('/api/data').then(res => res.json());
};

// 하드코딩된 URL
const getUser = (id) => fetch(`/api/users/${id}`);

// 에러 처리 없음
const createUser = async (data) => {
  const response = await fetch('/api/users', { method: 'POST', body: JSON.stringify(data) });
  return response.json(); // 에러 상황 처리 안됨
};

```

### ✅ 올바른 방법

```tsx
// 타입 안전한 API
const getData = async (): Promise<DataResponse> => {
  const response = await client.get<DataResponse>(ENDPOINTS.GET_DATA);
  return response.data;
};

// 중앙화된 엔드포인트 사용
const getUser = async (id: number): Promise<UserResponse> => {
  const url = `${USER_ENDPOINTS.GET_USER_DETAIL}/${id}`;
  const response = await client.get<UserResponse>(url);
  return response.data;
};
```