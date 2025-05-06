## InputText 스냅샷 버그

### 1. 배경 (Background)
- **발견 시점**: 공용 ModalProvider를 도입한 뒤, InputText를 모달 콘텐츠로 전달했을 때  
- **상황**:  
  - 호출부에서 `openModal(<InputText .../>)` 형태로 JSX만 넘기면,  
  - ModalProvider가 받은 노드를 포털로 렌더링하여 모달을 띄워주는 구조

### 2. 문제 정의 (Problem)
- **증상**: 사용자가 입력해도 텍스트가 화면에 갱신되지 않음  
- **재현 방법**:  
  1. 버튼 클릭 → `openModal(<InputText />)`  
  2. 모달 내 InputText에 타이핑  
  3. onChange 핸들러 로그는 정상 동작하나, 화면이 그대로 고정  

### 3. 원인 분석 (Root Cause)
- React 함수 컴포넌트는 매 렌더마다 새로운 클로저를 생성  
- 그러나 ModalProvider가 동일한 `<InputText>` 노드 인스턴스를 재사용하면서,  
  - 최초 렌더 시점의 `useState`, `useCallback` 클로저가 ‘스냅샷’처럼 고정  
  - 이후 상태 업데이트가 클로저에 반영되지 않아 화면이 갱신되지 않음  

### 4. 대안 검토 (Alternatives)

| 대안 번호 | 방식                             | 장점                                                | 단점                                                                                      |
|:-------:|:--------------------------------|:--------------------------------------------------|:----------------------------------------------------------------------------------------|
| ①       | renderContent 콜백<br/>`openModal({ renderContent: () => <InputText/> })` | - 매 호출 시점에 새로운 함수 클로저 생성<br/>- 상태 스냅샷 문제 해결 | - API 스펙 복잡도 증가<br/>- 호출부 가독성 저하<br/>- ModalProvider 내부 분기 로직 비대화 |
| ②       | 타입 기반 분기 처리<br/>`type: 'INPUT' \| 'CONFIRM'` | - 단일 객체 스펙 사용<br/>- 내부에서 switch-case로 처리 가능 | - ModalProvider에 모든 모달 로직 집중<br/>- 확장 시 코드 복잡도 급증                      |
| ③       | Compound Component 패턴<br/>`<Modal><Modal.Body>…` | - 레이아웃과 콘텐츠 완전 분리<br/>- 공통 레이아웃 재사용성 보장 | - 커스텀 모달마다 반복적 JSX 작성 필요<br/>- 호출부가 장황해짐                            |

> **키 포인트**: 어떤 방식을 써도 “누가(어디서) state를 생성·관리할 것인가” 책임이 모호해졌고, 유지보수·확장성에서 한계를 보였습니다.

### 5. 최종 설계 및 결정 근거 (Decision)
- **선택 방식**: `openModal(<MyCustomModal defaultValue={…} onSubmit={…}/>)` 형태로 **JSX 노드 자체 전달**  
- **결정 이유**:  
  1. **버그 완전 해소**  
     - 호출부에서 매번 새로운 `<MyCustomModal>` 생성 → 클로저가 최신 상태 반영  
  2. **단순 API**  
     - `openModal(<…/>)` 한 줄로 이해·사용 직관적  
  3. **높은 유연성 & 재사용성**  
     - 새 모달 추가 시 ModalProvider 수정 불필요  
     - 공용 Modal(CommonModal)만 감싸는 래퍼 컴포넌트 작성 → 모듈화 극대화  
  4. **테스트·디버깅 용이**  
     - 각 커스텀 모달을 독립 컴포넌트로 단위 테스트 가능  

### 6. 구현 상세 (Implementation)

```jsx
// ModalProvider.jsx
import { createPortal } from 'react-dom';
import { useModalContext } from './ModalContext';

export function ModalProvider() {
  const { modalNode, closeModal } = useModalContext();
  return (
    <>
      {modalNode && createPortal(modalNode, document.getElementById('modal-root'))}
    </>
  );
}

// Modal.jsx (레이아웃 제공)
const Modal = ({ title, children, action, onClose }) => {
  return (
    <ModalOverlay>
      <ModalContainer>
        <ModalContents>
          <ModalTitle>{title}</ModalTitle>
          {children}
        </ModalContents>
        <ModalActions>
          <Button key="cancle" onClick={onClose} variant="weak">
            취소
          </Button>
          <Button
            key="confirm"
            onClick={action.onClick}
            variant={action.variant}
            disabled={action.disabled}
          >
            {action.label}
          </Button>
        </ModalActions>
      </ModalContainer>
    </ModalOverlay>
  );
};


// MyCustomModal.jsx (커스텀 모달 예시)
export default function AddInputModalContent({ onSubmit, onClose }) {
  const [value, setValue] = useState('');

  const { title, placeholder, action } = ADD_MODAL_CONFIG;

  return (
    <Modal
      title={title}
      action={{
        label: action.label,
        onClick: () => onSubmit(value),
        variant: action.variant,
        disabled: value.length === 0,
      }}
      onClose={onClose}
    >
      <TextInput
        value={value}
        placeholderText={placeholder}
        onChange={setValue}
      />
    </Modal>
  );
}

```

### 7. 결과 및 회고 (Result & Lessons)
- **버그 해결**: InputText가 항상 최신 상태로 렌더되어 입력·수정 정상 동작  
- **가독성 개선**: 호출부에서 JSX만 보면 모달 구조 파악 가능  
- **유지보수성 향상**: ModalProvider 코드 변경 없이 새 모달 추가 가능  
- **배운 점**:  
  - React 클로저 특성과 Portal 패턴의 결합이 어떠한 문제를 일으키는지 체감  
  - “책임의 분리”가 API 단순화 및 테스트 용이성에 결정적 역할  

### 8. 부록 (Appendix)
- [관련 PR #30](https://github.com/wan0514/fe-bye2money/pull/30)
