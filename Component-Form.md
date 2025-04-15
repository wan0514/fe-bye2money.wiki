# 입력폼 상태 관리 및 수정 흐름 설계 문서

## 1. 고민한 문제

- 입력폼의 상태를 어디서 관리해야 하는가?
- 다른 컴포넌트(예: RecordList)에서 수정하려는 데이터를 선택했을 때,
  기존에 작성 중이던 입력 값과 충돌이 발생하지는 않는가?
- Context를 도입할 필요성이 있는가, 아니면 props로도 충분한가?
- `formData`와 `editingRecord`를 어떤 관계로 유지할 것인가?

---

## 2. 고려했던 설계 방식

| 설계안 | 설명 | 장점 | 단점 |
|--------|------|------|------|
| ① 부모 상태 단일 소유 + props 전달 | 모든 상태를 상위 컴포넌트가 보유, 입력폼은 dumb하게 구성 | 데이터 흐름이 명확하고 예측 가능함 | props drilling 발생 가능 |
| ② Context API 사용 | 입력폼과 리스트가 공유하는 상태를 context로 감쌈 | props 전달 없이 사용 가능 | 추적이 어려움, 로직이 분산됨 |
| ③ 입력폼이 자체 상태를 보유 | `formData`를 FormInput 내부에서 관리 | 입력폼 컴포넌트의 독립성 증가 | 상위에서 제어하기 어려움, 복잡도 증가 |

---

## 3. 최종 선택한 설계 구조

### 상태 구조

- `editingRecord`: 현재 수정 중인 항목 (null이면 신규 작성)
- `formData`: 입력폼에 바인딩되는 실제 값
- 이 둘 모두 **부모 컴포넌트가 보유**함

### 동작 흐름

- `RecordItem` 클릭 시 → `setEditingRecord(record)`
- `editingRecord`가 바뀌면 → `useEffect`로 `formData`에 값을 주입
- `FormInput`은 `formData`, `setFormData`, `onSubmit` 등의 props만 받아 렌더링
- 입력폼은 **상태를 갖지 않음**, 완전한 dumb 컴포넌트

---

## 4. 이벤트 흐름

### A. 신규 작성 흐름

```
[페이지 진입 또는 수정 취소]
↓
setEditingRecord(null)
setFormData(initialFormState)

↓
<FormInput formData={formData} />

[사용자 입력 → setFormData() 호출]

[제출 → onSubmit() 호출 → addNewRecord()]
↓
setFormData(initialFormState)
```

---

### B. 수정 흐름

```
[RecordItem 클릭]
↓
setEditingRecord(record)
setFormData(record)

↓
<FormInput formData={record} editingRecord={record} />

[입력 → setFormData()로 값 수정]

[제출 → onSubmit() 호출 → updateRecord()]
↓
setEditingRecord(null)
setFormData(initialFormState)
```

---

## 5. 판단의 근거

- 상태를 상위에 두면 **입력 흐름과 제어 권한이 명확**
- 입력폼은 dumb하게 유지하여 **재사용성과 테스트 용이성 확보**
- 추후 기능 확장(예: 입력 중 알림)에도 유리한 상태 구조
- 전체 데이터 흐름을 **단방향으로 유지**할 수 있음
---

## 6. 유효성 검사 처리 설계

### 📌 유효성 검사의 위치
- 각 입력 필드의 형식, 필수 여부, 제약 조건 등은 **FormInput 컴포넌트 내부에서 처리**합니다.
- 예를 들어:
  - 금액(`amount`)은 숫자이며 0보다 커야 함
  - 설명(`description`)은 32자 이하여야 함
  - 날짜, 카테고리, 결제수단은 모두 필수

### 📌 유효성 상태 관리
- `FormInput` 내부에서 `isValid` 상태를 관리하며, `formData` 변경 시마다 검증 수행
- 해당 상태에 따라 **제출 버튼 활성화 여부를 제어**합니다.

```js
const [isValid, setIsValid] = useState(false);

useEffect(() => {
  const valid =
    formData.amount > 0 &&
    formData.description.length <= 32 &&
    formData.date &&
    formData.category &&
    formData.payment;

  setIsValid(valid);
}, [formData]);
```

### 📌 제출 흐름
- 유효할 경우에만 `onSubmit()`을 호출합니다.
- 제출 이후의 로직(저장, 리스트 업데이트 등)은 부모에서 처리합니다.

```jsx
<button
  type="submit"
  disabled={!isValid}
  onClick={() => isValid && onSubmit()}
>
  {editingRecord ? '수정하기' : '추가하기'}
</button>
```

### 책임 분리 요약

| 역할 | 처리 위치 |
|------|-----------|
| 유효성 검사 로직 | `FormInput` 내부 |
| 버튼 활성화 제어 | `FormInput` 내부 |
| 제출 처리 트리거 | `FormInput` → props.onSubmit() |
| 저장/수정/초기화 | 부모 컴포넌트 |
---

## 7. 결제수단 DropDown의 데이터 fetch 및 상태 관리

### 📌 결제수단은 서버에서 받아야 하는 데이터입니다.
- 새로고침 시에도 유지되어야 하므로, 클라이언트 측에서 상태로 보관해야 합니다.
- 사용자가 과거에 추가한 결제수단을 기억하기 위해 **서버로부터 fetch**해야 합니다.

### 📌 어디서 fetch할까?
- ❌ FormInput 내부에서 fetch하면 책임이 무거워지고 재사용/테스트가 어려움
- ✅ 따라서 **부모 컴포넌트(RecordsPage)**에서 한 번만 fetch하고, 상태로 보관한 뒤, props로 전달하는 방식이 적절합니다.

### 구성 예시

```jsx
// 부모 컴포넌트 (RecordsPage)
const [paymentMethods, setPaymentMethods] = useState([]);

useEffect(() => {
  fetch('/api/payment-methods')
    .then(res => res.json())
    .then(data => setPaymentMethods(data));
}, []);

<FormInput
  ...
  paymentMethods={paymentMethods}
/>
```

```jsx
// FormInput 내부
<DropDown
  options={paymentMethods}
  value={formData.payment}
  onChange={(v) => setFormData({ ...formData, payment: v })}
/>
```

### 책임 분리 요약

| 책임 | 처리 위치 |
|------|-----------|
| 결제수단 목록 fetch | 부모 컴포넌트 |
| 드롭다운 렌더링 | FormInput 내부 |
| 실제 옵션 변경 | DropDown + setFormData |
| 입력폼 역할 | 상태 없이 props만 받고 렌더링
