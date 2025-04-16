# Wise Wallet 프로젝트 Wiki

이곳은 Wise Wallet 프로젝트의 설계와 구현 과정을 기록하는 공간입니다.

## 프로젝트 개요
- React + Vite 기반 가계부 앱
- Emotion으로 디자인 시스템 구현
- 입력/수정/필터링/모달 등 다양한 UI 상태 처리

## 프로젝트 설계

### 설계 목적

상태 흐름과 각 레이어의 역할을 명확히 하기 위함입니다.
이전 뉴스스탠드 프로젝트에서는 구독 기능 흐름을 충분히 고려하지 않은 채 설계를 진행하여 상태 관리에 문제가 발생했고,

특정 레이어에 과도한 책임이 집중되는 구조적 한계도 있었습니다.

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

## 기술 스택 및 도구
- React, Vite, Emotion
- Notion, Figma

> 자세한 내용은 위 링크를 통해 각 항목별로 확인해주세요.