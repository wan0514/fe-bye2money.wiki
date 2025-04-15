# 수입·지출 내역 리스트 기능 설계 (도메인 중심 구조 기준)

## 폴더 구조

```
src/
├── features/
│   └── record/
│       ├── components/
│       │   ├── ListHeader.jsx           # 상단 필터/총합 영역
│       │   ├── ListContainer.jsx        # 리스트 전체 영역
│       │   ├── DailyGroup.jsx           # 날짜별 그룹 컴포넌트
│       │   ├── GroupHeader.jsx          # 날짜별 상단 요약
│       │   └── RecordItem.jsx           # 개별 수입/지출 항목
│       ├── hooks/
│       │   └── useRecordFilter.js       # 수입/지출 필터 관리 (선택사항)
│       ├── utils/
│       │   └── groupByDate.js           # 날짜별 그룹 유틸
│       ├── RecordPage.jsx               # 해당 도메인 페이지 (Entry Point)
│       └── types.js                     # Record 타입 정의 (선택사항)
```

---

## 1. RecordPage.jsx

- 역할:
    페이지 단위 진입 컴포넌트. 데이터를 fetch하거나 state를 보유하며, 하위 컴포넌트에 필요한 데이터를 분기/전달함.
- 상태
    - `records`: 전체 내역 리스트
    - `filterState`: `{ income: boolean, expense: boolean }` 형태의 수입/지출 필터 상태
    - `editingRecord`: 현재 수정 중인 레코드 객체
- 로직
    - 수입/지출 필터링
    - 총합 계산
    - 하위 컴포넌트에 props 전달

---

## 2. components/ListHeader.jsx

- 역할:
    상단 요약 영역 — 전체 내역 수, 수입합계, 지출합계 표시 및 필터 상태 변경
- 받는 props
    - `totalLength`: 전체 레코드 수
    - `incomeTotal`: 현재 필터링된 수입 총합
    - `expenseTotal`: 현재 필터링된 지출 총합
    - `filterState`: 수입/지출 필터 상태 (`{ income: boolean, expense: boolean }`)
    - `setFilterState`: 필터 상태를 변경하는 함수

---

## 3. components/ListContainer.jsx

- 역할:
    필터링된 데이터를 날짜별로 묶어서 렌더링하는 영역
- 받는 props
    - `records`: 필터링된 레코드 배열
    - `onEdit(record)`: 수정하려는 레코드를 넘기는 함수
    - `onDelete(id)`: 삭제할 레코드의 ID를 넘기는 함수
- 내부 로직
    - `groupByDate(records)` 유틸 함수 사용
    - `DailyGroup` 컴포넌트를 날짜별로 map

---

## 4. components/DailyGroup.jsx

- 역할:
    하나의 날짜 그룹 렌더링 (날짜, 요약, 개별 레코드 포함)
- 받는 props
    - `date`: 해당 그룹의 날짜 문자열 (예: 2025-04-10)
    - `day`: 요일 문자열 (예: 목)
    - `incomeSum`: 해당 날짜의 수입 총합
    - `expenseSum`: 해당 날짜의 지출 총합
    - `items`: 해당 날짜에 해당하는 레코드 리스트
    - `onEdit(record)`: 수정용 콜백
    - `onDelete(id)`: 삭제용 콜백

---

## 5. components/GroupHeader.jsx

- 역할:
    날짜별 리스트 상단 헤더 영역 (날짜 + 요약 금액)
- 받는 props
    - `date`: 날짜 문자열
    - `day`: 요일 문자열
    - `incomeSum`: 해당 날짜의 수입 총합
    - `expenseSum`: 해당 날짜의 지출 총합

---

## 6. components/RecordItem.jsx

- 역할:
    하나의 수입/지출 내역을 보여주는 항목. hover 시 삭제 버튼, 클릭 시 수정 트리거.
- 받는 props
    - `record`: 렌더링할 레코드 객체
    - `onEdit(record)`: 수정 트리거 함수
    - `onDelete(recordId)`: 삭제 트리거 함수

---

## utils/groupByDate.js

- 역할:
    내역 배열을 날짜 기준으로 그룹핑하여, 다음과 같은 형태로 변환:

```
[
  {
    date: '2025-04-10',
    day: '목',
    totalIncome: 20000,
    totalExpense: 12000,
    items: [ ... ]
  },
  ...
]
```

---

## 추후 고려할 사항
- useReducer를 사용해서 액션만 정리하고, 해당 로직을 분리하는 방식 고려 중