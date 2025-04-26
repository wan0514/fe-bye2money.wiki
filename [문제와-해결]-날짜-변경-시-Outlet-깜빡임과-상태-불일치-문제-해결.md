# 날짜 변경 시 Outlet 깜빡임과 상태 불일치 문제 해결

## 문제의 배경

날짜(year/month) 파라미터를 변경할 때마다 `Outlet`(입력폼과 내역리스트)이 깜빡이는 현상이 발생했습니다.  

https://github.com/user-attachments/assets/79e0a750-6bbd-4c06-94be-81f2c24cffc3

### 원인 파악
`React DevTools`로 확인해본 결과, 날짜가 변경될 때마다 `Outlet`이 **언마운트 → 마운트**를 반복하고 있었고, 이 과정에서 불필요한 리렌더링이 일어나고 있다는 것을 발견했습니다.


`React 공식 문서`를 확인해보니 문제를 더 정확히 인지할 수 있었습니다.

공식 문서의 예제는 상태에 따라 조건부로 반환하고 있었고, Counter 컴포넌트는 아래 조건부로 인해 unmount -> mouont를 반복합니다.

```jsx
 return (
    <div>
      {isPaused ? (
        <p>See you later!</p>
      ) : (
        <Counter />
      )}
```
<img width="830" alt="스크린샷 2025-04-27 오전 12 24 32" src="https://github.com/user-attachments/assets/0f550cd2-9cf0-4f6a-83e7-fa9c6a504ecc" />


제 구조에서도 `loading`일 경우 `<div>loading...</div>`를, 완료되면 `<Outlet />`을 반환하고 있었는데,  
이 방식은 `loading` 상태가 true로 바뀔 때 **기존 Outlet을 재사용하지 않고** 컴포넌트 자체를 언마운트시키는 문제가 있었고 공식문서 예시와 동일했습니다.

Outlet은 고정된 채로 Props만 변경되기를 기대했지만, 실제로는 구조적으로 계속 mount/unmount가 발생하고 있었습니다.
게다가 Outlet이 HomePage일 경우, record 상태변화로 리랜더링이 일어날 필요 없는 Form이 unmount와 mount를 반복하고 있었습니다.

### 기존 문제 코드

```jsx
return (
  <ContentWrapper>
    {loading ? (
      <div>loading...</div>
    ) : (
      <Outlet context={{ records, dispatch }} />
    )}
  </ContentWrapper>
);
```

## 문제 분석

- `Outlet` 컴포넌트 자체가 `loading` 여부에 따라 교체되고 있었음
- 따라서 날짜가 변경될 때마다 Outlet이 언마운트되었다가 다시 마운트되며 깜빡임 발생
- 추가로, fetch 실패 시 `records`를 초기화하지 않아 이전 데이터를 계속 사용하는 문제가 존재

## 해결 과정

### 1. 깜빡임 문제 해결

- `loading` 상태에 따라 Outlet을 보여줄지 말지를 **Outlet 내부에서 제어**하도록 수정했습니다.
- 이렇게 하면 Outlet 컴포넌트 자체는 고정되고, 내부 렌더링 로직만 바뀌므로 mount/unmount가 발생하지 않습니다.
- 결과적으로 깜빡임 현상이 사라졌습니다.

### 2. fetch 실패 시 이전 데이터 유지 문제 해결

- 기존에는 fetch 실패(error) 시에도 `records` 상태를 초기화하지 않아 이전 데이터를 계속 보여주는 문제가 있었습니다.
- 이를 해결하기 위해 `year/month`가 변경될 때마다 **records를 빈 배열로 초기화**하도록 했습니다.
- 즉, 새로운 데이터를 받아오기 전에 항상 초기화하여 **stale 데이터**를 제거했습니다.

### 3. 사용자 경험 향상: 에러 및 빈 상태 메시지 추가

단순히 빈 배열을 보여주는 것만으로는 사용자 경험이 좋지 않다고 판단했습니다.  
따라서 상황에 맞는 안내 메시지를 추가했습니다.

- **에러 발생 시**: "내역을 불러오지 못했습니다. 다시 시도해주세요" 문구와 함께 `refetch` 버튼 제공
- **빈 데이터일 시**: "내역이 존재하지 않습니다. 작성해보세요!" 문구 노출

이를 위해 공통 `Message` 컴포넌트를 생성하고, 다음처럼 상황에 맞게 분기했습니다.

```jsx
export default function RecordList({
  recordData,
  onSelect,
  onDelete,
  editingId,
}) {
  const { error, fetchRecords } = useOutletContext();

  if (error) return <ErrorMessage onRetry={fetchRecords} />;
  if (recordData.length === 0) return <EmptyMessage />;

  return (
    // records list rendering
  );
}
```

또한 `useFetchRecordsByDate` 훅에서는 `refetch` 함수를 추가해 error 발생 시 재요청할 수 있도록 했습니다.  
이 `refetch` 함수는 Outlet Context를 통해 하위 컴포넌트에서도 접근 가능하게 했습니다.

---

## 최종 결과

- 날짜 변경 시 깜빡임 현상 제거
- Form은 기존 컴포넌트를 재사용함.(unmount -> mouont 반복 x)
- fetch 실패 시 stale 데이터 초기화
- 에러 및 빈 데이터에 대한 사용자 안내 메시지 제공
- `useFetchRecordsByDate` 훅에 `refetch` 기능 추가하여 재요청 가능

## 정리

이번 문제를 통해 단순히 "버그를 고쳤다"를 넘어서,  
**React의 컴포넌트 생명주기(mount/unmount 흐름)**, **상태 초기화 타이밍**, **사용자 경험 향상(UI/UX)**,  
그리고 **Context를 통한 데이터 및 함수 전달 구조**까지 깊이 고민하고 개선할 수 있었습니다.

