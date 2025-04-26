
## 1. 문제 배경

- **UX 요구사항**: 리스트에 표시된 내역(Item)을 클릭해 수정 모드로 진입하면, 해당 아이템에 hover 스타일(회색 배경, 삭제 버튼 노출, 금액 이동)이 **항상 고정**되어야 함.
- **기존 동작**: 순수 CSS `:hover`만 사용해 마우스 오버 시에만 스타일이 적용되어, 수정 모드 진입 후에는 hover를 유지할 수 없었음.

## 2. 고민했던 설계

1. **originalData 기반 관리**  
   - `originalFormData` 상태에 전체 레코드를 저장하고, `originalFormData.id === record.id`인지 비교해 수정 중인 아이템을 판별.
   - CSS `:hover` 외에 `isEditing` 프롭으로 동일한 스타일을 추가 적용.
   - **장점**: 상태(state)가 하나뿐, 코드 간결.
   - **단점**: UI 상태(`hover`)와 도메인 상태(`editing`)가 섞였다고 느껴질 수 있으며, hover 세밀 제어 한계.

2. **hoveredId 분리 관리**  
   - `hoveredId`라는 UI 전용 상태를 추가로 두고, `onMouseEnter`/`onMouseLeave`로 관리.
   - 수정 모드 진입 시에도 `hoveredId = record.id`로 고정.
   - **장점**: UI hover와 editing 로직 완전 분리, 세밀 UX 제어 가능.
   - **단점**: 상태 추가, 이벤트 핸들러 코드 증가.

## 3. 문제 및 해결

### 3.1. 수정 모드 hover 유지 불가

- **문제 상세**: 
  - 사용자가 리스트 아이템을 클릭해 수정 모드로 진입하면, CSS `:hover`는 “마우스가 올려진 상태”만 반영합니다.
  - 수정 모드에서는 마우스가 다른 곳으로 이동해도 해당 항목에 hover 스타일(회색 배경, 삭제 버튼 노출, 금액 이동)이 사라져, UI가 깜빡이고 일관된 강조 효과를 제공하지 못합니다.
  - 이로 인해 사용자는 현재 편집 중인 항목이 어떤 것인지 시각적으로 파악하기 어렵습니다.

- **해결 상세**:
  1. **스타일 조각 추출**: `hoveredStyles(theme)` 함수를 만들어, hover 시 필요한 CSS 속성(`background-color`, `.delete-button` 노출, `.amount` 이동)을 한 곳에 정의했습니다.

  2. **`styled` 컴포넌트에 적용**: `Item` 컴포넌트 내부에서
     - `&:hover { ${({ theme }) => hoveredStyles(theme)} }`로 기본 hover 효과를 유지하고,
     - `\${({ isEditing, theme }) => isEditing && hoveredStyles(theme)}`를 통해 수정 모드인 경우에도 동일 스타일을 항상 적용하도록 설정했습니다.

  3. **결과**: 
     - 일반 hover 시와 동일한 시각 효과를 제공하면서도, 수정 모드 진입 시에는 마우스 이동에 상관없이 계속 강조가 유지되어 사용자 경험을 크게 향상시켰습니다.

### 3.2. 삭제 시 폼 리셋 누락 및 부작용

- **문제 상세**:
  - 삭제 버튼 클릭 시 `onDelete(record.id)`만 호출되어, 상태에서 레코드는 제거되나 입력 폼(`formData`)과 `originalFormData`는 변하지 않습니다.
  - 이를 보완해 단순히 `handleDelete` 내부에서 `handleReset()`을 호출하면, 수정 중인 A 항목이 아닌 B 항목을 삭제해도 A가 편집 모드에서 빠져나가 불필요하게 폼이 초기화되는 부작용이 발생합니다.

- **해결 상세**:
  1. **`isEditing` 플래그 전달**: `RecordItem`의 `handleDelete`에서 `onDelete(record.id, isEditing)` 형태로, 삭제 시점에 해당 레코드가 현재 편집 중인지 알려주는 boolean 값을 함께 부모로 전달합니다.
  2. **조건부 리셋**: `HomePage`의 `handleDelete`에서 인자로 받은 `isEditing`만 체크하여, `true`일 때만 `handleReset()`을 호출하도록 분기 처리합니다.

  3. **결과**: 
     - B 항목 삭제 시 A 편집 모드가 유지되고,
     - A를 삭제할 때만 폼이 초기화되어 의도한 대로 동작합니다.

### 3.3. 클로저 의존성 vs 파라미터 전달

- **문제 상세**:
  - `handleDelete` 내부에서 `formData`나 `originalFormData`를 직접 참조하는 방식은 자바스크립트 클로저에 의존해 최신 상태를 가져오지만, `useCallback` 같은 훅과 함께 사용할 때 의존성 배열에 상태를 정확히 포함해야만 합니다.
  - 이를 놓치면 **stale closure** 버그가 발생해, 삭제 시점에 잘못된(이전) `formData`를 참조하거나, 함수가 최신 상태를 반영하지 못하는 문제가 생깁니다.
  - 또한 클로저 의존은 단위 테스트 작성 시에도 외부 상태를 모킹해야 해 복잡도를 높입니다.

- **해결 상세**:
  1. **명시적 파라미터 전달**: `handleDelete(recordId, isEditing)` 혹은 `handleDelete(recordId, editingId)` 형태로 현재 편집 중 여부나 ID를 파라미터로 전달합니다.
  2. **함수 순수성 유지**: 함수 내부에서는 클로저 상태를 참조하지 않고, 전달받은 인자만을 이용해 로직을 수행하도록 하여, 최적화 훅(`useCallback`)과 독립적으로 안전하게 동작하고, 테스트도 간단해집니다.

  3. **결과**: 
     - **의존성 버그** 없이 항상 최신 상태를 기반으로 동작하며,
     - 테스트 시 `handleDelete`만 단위로 호출해 결과를 쉽게 검증할 수 있습니다.