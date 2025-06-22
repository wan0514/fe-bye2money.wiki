# Wise Wallet 프로젝트 Wiki

이곳은 Wise Wallet 프로젝트의 설계와 구현 과정을 기록하는 공간입니다.

## 프로젝트 개요
- React + Vite 기반 가계부 앱
- Emotion으로 디자인 시스템 구현
- 입력/수정/필터링/모달 등 다양한 UI 상태 처리

## 프로젝트 설계

### 설계 목적

상태 흐름과 각 레이어의 역할을 명확히 하기 위함입니다.
이전 뉴스스탠드 프로젝트에서는 구독 기능 흐름을 충분히 고려하지 않은 채 설계를 진행하여 상태 관리에 문제가 발생했고, 특정 레이어에 과도한 책임이 집중되는 구조적 한계도 있었습니다.

이번에는 이러한 문제를 반복하지 않기 위해, 사전에 상태 흐름을 정리하고 레이어별 역할을 분리하여 보다 견고한 구조를 설계하고자 했습니다.

### 주요 설계 문서

- [컴포넌트 설계 원칙](Component-Design-Principles)
- [Header 컴포넌트 설계](Component-Header)
- [입력폼 컴포넌트 설계](Component-Form)
- [모달 설계](Component-Modal)
- [내역 리스트 설계](Component-RecordList)
- [상태 흐름](State-Flow)
- [데이터 구조](Data-Structure)
- [폴더 구조](Folder-Structure)


## 주요 문제와 해결

- [InputText 스냅샷 버그](https://github.com/wan0514/fe-bye2money/wiki/%5B%EB%AC%B8%EC%A0%9C%EC%99%80-%ED%95%B4%EA%B2%B0%5D-InputText-%EC%8A%A4%EB%83%89%EC%83%B7-%EB%B2%84%EA%B7%B8)  
- [날짜 변경 시 Outlet 깜빡임과 상태 불일치 문제 해결](https://github.com/wan0514/fe-bye2money/wiki/%5B%EB%AC%B8%EC%A0%9C%EC%99%80-%ED%95%B4%EA%B2%B0%5D-%EB%82%A0%EC%A7%9C-%EB%B3%80%EA%B2%BD-%EC%8B%9C-Outlet-%EA%B9%9C%EB%B9%A1%EC%9E%84%EA%B3%BC-%EC%83%81%ED%83%9C-%EB%B6%88%EC%9D%BC%EC%B9%98-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0)  
- [너무 많은 책임을 갖고 있던 handleSubmit 어떻게 개선할까?](https://github.com/wan0514/fe-bye2money/wiki/%5B%EB%AC%B8%EC%A0%9C%EC%99%80-%ED%95%B4%EA%B2%B0%5D-%EB%84%88%EB%AC%B4-%EB%A7%8E%EC%9D%80-%EC%B1%85%EC%9E%84%EC%9D%84-%EA%B0%96%EA%B3%A0-%EC%9E%88%EB%8D%98-handleSubmit-%EC%96%B4%EB%96%BB%EA%B2%8C-%EB%A6%AC%ED%8C%A9%ED%86%A0%EB%A7%81-%ED%95%A0%EA%B9%8C%3F)  
- [수정하려던 아이템을 삭제할 경우, 입력 폼에 수정 중이던 데이터가 남아있던 문제](https://github.com/wan0514/fe-bye2money/wiki/%5B%EB%AC%B8%EC%A0%9C%EC%99%80-%ED%95%B4%EA%B2%B0%5D-%EC%88%98%EC%A0%95%ED%95%98%EB%A0%A4%EB%8D%98-%EC%95%84%EC%9D%B4%ED%85%9C%EC%9D%84-%EC%82%AD%EC%A0%9C%ED%95%A0-%EA%B2%BD%EC%9A%B0,-%EC%9E%85%EB%A0%A5-%ED%8F%BC(formData)%EC%97%90-%EC%88%98%EC%A0%95-%EC%A4%91%EC%9D%B4%EB%8D%98-%EC%83%81%ED%83%9C%EA%B0%80-%EB%82%A8%EC%95%84%EC%9E%88%EB%8D%98-%EB%AC%B8%EC%A0%9C)  
- [어떻게 내역이 수정중일 때 hover, selected 상태를 유지할 수 있을까?](https://github.com/wan0514/fe-bye2money/wiki/%5B%EB%AC%B8%EC%A0%9C%EC%99%80-%ED%95%B4%EA%B2%B0%5D-%EC%96%B4%EB%96%BB%EA%B2%8C-%EB%82%B4%EC%97%AD%EC%9D%B4-%EC%88%98%EC%A0%95%EC%A4%91%EC%9D%BC-%EB%95%8C-hover,selected-%EC%83%81%ED%83%9C%EB%A5%BC-%EC%9C%A0%EC%A7%80%ED%95%98%EA%B2%8C-%ED%95%A0-%EC%88%98-%EC%9E%88%EC%9D%84%EA%B9%8C%3F)  
- [입력폼 상태 설계 변경 과정](https://github.com/wan0514/fe-bye2money/wiki/%5B%EB%AC%B8%EC%A0%9C%EC%99%80-%ED%95%B4%EA%B2%B0%5D-%EC%9E%85%EB%A0%A5%ED%8F%BC-%EC%83%81%ED%83%9C-%EC%84%A4%EA%B3%84-%EB%B3%80%EA%B2%BD-%EA%B3%BC%EC%A0%95)  
- [현재 월이 아님에도 생성한 내역이 추가되는 문제](https://github.com/wan0514/fe-bye2money/wiki/%5B%EB%AC%B8%EC%A0%9C%EC%99%80-%ED%95%B4%EA%B2%B0%5D-%ED%98%84%EC%9E%AC-%EC%9B%94%EC%9D%B4-%EC%95%84%EB%8B%98%EC%97%90%EB%8F%84-%EC%83%9D%EC%84%B1%ED%95%9C-%EB%82%B4%EC%97%AD%EC%9D%B4-%EC%B6%94%EA%B0%80%EB%90%98%EB%8A%94-%EB%AC%B8%EC%A0%9C)  
- [어떻게 수정 시 기존 값과 달라졌을 때만 제출 버튼을 활성화 시킬 수 있을까?](https://github.com/wan0514/fe-bye2money/wiki/%5B%EB%AC%B8%EC%A0%9C%EC%99%80%ED%95%B4%EA%B2%B0%5D-%EC%96%B4%EB%96%B4-%EC%88%98%EC%A0%95-%EC%8B%9C-%EA%B8%B0%EC%A1%B4-%EA%B0%92%EA%B3%BC-%EB%8B%AC%EB%9D%BC%EC%A1%8C%EC%9D%84-%EB%95%8C%EB%A7%8C-%EC%A0%9C%EC%B6%9C-%EB%B2%84%ED%8A%BC%EC%9D%84-%ED%99%9C%EC%84%B1%ED%99%94-%EC%8B%9C%ED%82%AC-%EC%88%98-%EC%9E%88%EC%9D%84%EA%B9%8C%3F)  

## 기술 스택 및 도구

이번 프로젝트의 주요 목적은 `설계`와 `React 랜더링 사이클과 상태 관리 능숙해지기`에 초점을 맞췄기 때문에 새로운 기술 스텍은 사용하지 않았습니다.

사용하는 기술을 깊게 이해하고 사용하는 것을 목적으로 합니다.

- React, Vite, Emotion
- Notion, Figma



> 자세한 내용은 위 링크를 통해 각 항목별로 확인해주세요.