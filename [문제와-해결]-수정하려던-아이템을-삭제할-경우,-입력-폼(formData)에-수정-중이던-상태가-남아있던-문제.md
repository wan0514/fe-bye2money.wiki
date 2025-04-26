
# Form 수정 모드 및 Hover 상태 관리 설계 및 문제 해결 기록

## 1. 문제 상황

수정 모드로 진입한 상태에서 **해당 아이템을 삭제**할 경우,  
**입력 폼(formData) 상태가 초기화되지 않는 문제**가 발생했습니다.

- 단순히 delete 핸들러에 formData 초기화 로직을 추가하는 것은 고려 대상이었습니다.
- 그러나 이 경우, 수정 중인 아이템(**a**)과 삭제하려는 아이템(**b**)가 다를 때에도 입력폼이 초기화되는 문제가 생깁니다.
- 이는 **원하는 흐름이 아닙니다**.

## 2. 설계한 흐름

삭제할 때,  
**삭제하려는 아이템이 현재 수정 중인 아이템**과 **같을 경우에만** 입력 폼(formData)과 원본 상태(originalFormData)를 초기화해야 합니다.

✅ **조건**: `삭제할 recordId === formData.id` 또는 `originalFormData.id`

## 3. 수정 중인 아이템 판별 방법

- **삭제할 recordId**와 **formData.id** 또는 **originalFormData.id**를 비교합니다.
- 둘 중 무엇을 비교해도 무방합니다.
- 생성과 수정 모두 같은 formData를 사용하고 있으며, 수정 중에는 formData와 originalFormData가 항상 동일하게 업데이트되기 때문입니다.

📌 **결론**: 수정 상태에서는 `formData.id === originalFormData.id`가 항상 성립합니다.

## 4. 선택 기준: formData vs originalFormData

- 의미상 `originalFormData`가 "수정하려던 원본 객체"라는 것을 나타냅니다.
- 따라서 **originalFormData.id**를 기준으로 비교하기로 결정하였습니다.

## 5. prop 흐름 및 구조

- 상위 컴포넌트(HomePage)에서 **editingId**를 내려줍니다.
- RecordItem 컴포넌트는 **isEditing** boolean 타입을 props로 받습니다.
- 삭제 시 `onDelete(record.id, isEditing)` 형태로 호출합니다.

## 6. 판별 책임 위치 결정

**판별 책임**을 어디에 둘지 고민했습니다.

- RecordItem이 직접 판단할 수도 있었고,
- onDelete 핸들러에서 판단할 수도 있었습니다.

최종 결정:

- RecordItem은 이미 **isEditing** 값을 가지고 있으므로,
- 삭제할 때 **isEditing**을 그대로 넘기고,
- **onDelete 핸들러가 초기화 여부를 판별**합니다.

→ 이렇게 하면 코드 흐름이 명확해지고, 책임이 분리되어 유지보수성이 높아집니다.

## 7. 클로저 의존성 고민

- HomePage 내부에 선언된 핸들러가 formData를 클로저로 직접 참조하는 방법도 가능했습니다.
- 그러나 이 방법은 훅(hook)이나 별도 함수로 로직을 분리할 때 유연성이 떨어집니다.

따라서 명시적으로 파라미터를 넘겨서 처리하는 방식(현재 방식)을 선택했습니다.

## 8. 문제 발생 당시 코드

```jsx
// RecordItem 컴포넌트
function handleDelete(e) {
  e.stopPropagation();
  onDelete(record.id); // ❌ 수정 중 여부를 알지 못하고 삭제만 요청함
}
```

**문제점**  
- 삭제 요청을 보낼 때 수정 중 여부(isEditing) 정보를 넘기지 않았습니다.
- 결과적으로 수정 중이던 아이템을 삭제해도 입력 폼이 초기화되지 않았습니다.

## 9. 수정된 코드 (해결)

```jsx
// RecordItem 컴포넌트
function handleDelete(e) {
  e.stopPropagation();
  onDelete(record.id, isEditing); // ✅ 수정: isEditing 정보도 함께 넘김
}

// 상위 컴포넌트(HomePage) onDelete 핸들러
function handleDelete(recordId, isEditing) {
  if (isEditing) {
    resetFormData(); // 수정 중이면 formData, originalData 모두 초기화
  }
  deleteRecord(recordId); // 해당 아이템 삭제
}
```

## 10. 전체 흐름 다이어그램

```plaintext
[아이템 클릭]
    ↓
[originalFormData.id = item.id 설정]
    ↓
[수정 모드 진입 및 hover 고정]
    ↓
(삭제 버튼 클릭)
    ↓
[onDelete 호출 (record.id, isEditing)]
    ↓
(isEditing 여부에 따라)
   ↙                    ↘
[수정 중이었다면]      [수정 중 아니었다면]
resetFormData()         아무것도 하지 않음
   ↓                     ↓
deleteRecord(record.id)  deleteRecord(record.id)
```

## 11. 최종 정리

- 삭제 시, **삭제하려는 아이템이 현재 수정 중인 아이템일 경우에만 입력 폼을 초기화**합니다.
- 판별 기준은 **originalFormData.id**를 사용합니다.
- **RecordItem → onDelete** 구조로 책임을 명확히 분리합니다.
- 클로저 의존성을 피하고, 명시적 파라미터 전달을 통해 코드 확장성과 유지보수성을 확보했습니다.
