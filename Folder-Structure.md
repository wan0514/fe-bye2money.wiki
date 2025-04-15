
# 폴더 구조 설계 기록

## 고민의 배경

이번 프로젝트는 수입/지출 내역을 다루는 **가계부 애플리케이션**으로, 다음과 같은 구조적 특징을 가집니다:

- 주요 페이지는 `/home/:year/:month`, `/calendar/:year/:month`, `/stat/:year/:month`
- 모든 페이지가 **동일한 데이터를 fetch**하여, 다른 방식으로 시각화만 다름
- 모달, 입력폼, 헤더 등은 여러 곳에서 사용되는 **재사용 컴포넌트**가 존재함

이러한 구조 속에서 "**폴더를 어떻게 나눌 것인가?**"에 대한 고민이 시작됐습니다.

---

## 고려한 폴더 구조 방식

### 1. 기능별 구조 (feature-driven)
```
features/
  ├── form/
  ├── list/
  ├── calendar/
  ├── stats/
```
- ✅ 역할 단위로 코드를 보기 좋음
- ❌ 같은 도메인끼리 분리됨 → 맥락 파악 어려움

### 2. 도메인 중심 구조 (domain-driven)
```
features/
  ├── record/
      ├── form/
      ├── list/
  ├── calendar/
  ├── stats/
```
- ✅ 도메인별로 응집도 높고 맥락 명확
- ✅ 해당 기능의 흐름을 한 폴더에서 모두 볼 수 있음
- → 이 방식으로 최종 결정

#### 선택한 이유
- “record”라는 도메인이 내역 보기/입력/수정/삭제를 모두 포함하는 복합 도메인이었기 때문에
- 기능 중심으로 나누기보다는 도메인으로 묶고 내부적으로 기능 단위로 쪼개는 것이 더 일관성 있었음
- 프로젝트의 중장기적 확장을 고려하면 도메인 기반의 응집도가 유지보수에 유리하다고 판단됨

---

## 최종 폴더 구조

```
src/
├── app/
│   ├── App.jsx
│   ├── main.jsx
│   ├── router.jsx
│   ├── theme.js
│
├── layouts/
│   └── MainLayout.jsx
│
├── features/
│   ├── header/
│   │   ├── Header.jsx
│   │   ├── Logo.jsx
│   │   ├── MonthNavigator.jsx
│   │   ├── ViewTabs.jsx
│   │   └── hooks/
│
│   ├── record/
│   │   ├── index.jsx
│   │   ├── hooks/
│   │   ├── utils/
│   │   ├── components/
│   │   └── form/
│   │       ├── Form.jsx
│   │       ├── hooks/
│   │       └── components/
│   ├── calendar/
│   │   ├── index.jsx
│   │   ├── hooks/
│   │   ├── utils/
│   │   └── components/
│
│   ├── stats/
│   │   ├── index.jsx
│   │   ├── hooks/
│   │   ├── utils/
│   │   └── components/
│
├── pages/
│   ├── HomePage.jsx
│   ├── CalendarPage.jsx
│   └── StatsPage.jsx
│
├── modal/
│
├── shared/
│   ├── components/
│   │   ├── Button.jsx
│   │   ├── Input.jsx
│   │   ├── Text.jsx
│   │   ├── ModalFrame.jsx
│   │   └── Dropdown/
│   ├── hooks/
│   ├── constants/
│   ├── styles/
│   └── utils/
```

---

## 폴더별 역할 설명

### `app/`
- **앱의 엔트리포인트와 전역 설정**을 담당
- `main.jsx`: ReactDOM 마운트 및 라우터 설정
- `App.jsx`: 전체 앱의 최상위 구조
- `router.jsx`: 라우팅 테이블 정의
- `theme.js`: 공통 디자인 토큰 정의

### `layouts/`
- 페이지 단위 레이아웃 컴포넌트
- 헤더 등 반복되는 UI 틀 제공

### `features/`
- **도메인 중심 기능 단위 구조**
- 예: `record`는 내역 보기 + 입력 폼 + 상태 관리 포함
  - `components/`: 실제 렌더링 UI
  - `form/`: 입력 관련 컴포넌트 및 상태 훅
  - `model/`: 상태 관리 로직 (e.g. reducer, 데이터 관리 훅)
- `calendar`, `stats`도 동일한 패턴으로 구성

### `pages/`
- **라우팅 단위의 Page 컴포넌트**
- 각 Page는:
  - URL 파라미터에서 연/월을 추출하고
  - 커스텀 훅으로 데이터를 fetch한 뒤
  - View 컴포넌트에 전달하는 역할만 수행
- 예: `HomePage.jsx`, `CalendarPage.jsx`, `StatsPage.jsx`

### `modal/`
- **전역 모달 시스템을 관리**
- `ModalContext`를 통해 열기/닫기 제어
- 모달 컴포넌트들은 여기에서 통합

### `shared/`
- **전역에서 재사용되는 컴포넌트/훅/유틸/스타일**
- 예: `Button`, `Input`, `Dropdown`, `useDropdown`, `constants`, `styles`, `types`, `utils` 등

---

## 설계 의도 요약

| 원칙 | 반영된 구조 |
|------|-------------|
| 역할과 책임을 분리 | `app`, `pages`, `features`, `shared` 나눔 |
| 도메인 응집도 강화 | `features/record/`에 입력, 리스트, 상태 모듈 모두 포함 |
| 재사용성과 유지보수성 | `shared`를 활용해 중복 최소화 |
| 테스트 편의성 | 폴더 단위로 단위 테스트 대상이 명확 |

---

## 폴더명 `features/`의 의미와 선택 이유

### 도메인 중심인데 왜 `features/`?

`features/`라는 폴더명은 원래 **기능 단위 구조(feature-driven structure)**에서 유래된 이름입니다.  
하지만 이번 프로젝트는 **도메인 중심 구조**를 따르고 있기 때문에, 단어 자체만 보면 어색하게 느껴질 수 있습니다.

그럼에도 불구하고 `features/`를 선택한 이유는 다음과 같습니다:

### 선택 이유

1. **기존 생태계에서 가장 많이 쓰이는 명칭**
   - Redux Toolkit, CRA, Nx 등 다양한 기술 스택에서 `features/`를 표준처럼 사용
   - 다른 개발자와 공유할 때 인지적 부담이 적음

2. **도메인과 기능의 경계가 모호한 경우가 많음**
   - `record`는 수입/지출이라는 도메인인 동시에, 입력/리스트 출력이라는 기능을 포함
   - 결국 "하나의 관심사를 중심으로 묶는다"는 점에서 `feature`와 유사함

3. **철학은 도메인 중심, 이름은 실용주의 선택**
   - 구조는 도메인 응집도를 따르고, 이름은 익숙함을 따른 전략적 절충안

### 대안 폴더명도 고려함

| 대안 폴더명 | 특징 |
|-------------|------|
| `domains/`  | 도메인 중심 구조를 가장 명확하게 표현 |
| `modules/`  | 상태+뷰+로직을 한 덩어리로 구성한다는 의미 |
| `sections/` | 페이지 섹션 구분에 적합 |
| `contexts/` | 비즈니스 컨텍스트를 기준으로 나눌 때 사용 |

> 따라서 이번 프로젝트에서는 **도메인 중심의 철학을 갖되**,  
> **익숙한 이름인 `features/`를 유지**하기로 결정했습니다.

