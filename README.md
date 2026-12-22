# 지승호 (acht) — 게임 개발 학습 로그 & 포트폴리오

정보보안학과에서 공부하면서, **게임 클라이언트 프로그래머**와 **게임 보안**을 목표로 게임을 직접 만들며 배운 내용을 기록하는 저장소입니다.

네이버 블로그처럼 개발 일지와 트러블슈팅을 남기고, 쌓인 노하우는 AI 코딩 비서가 다시 참고할 수 있게 정리합니다.

- **이름**: 지승호 (acht)
- **전공**: 정보보안학과
- **목표 시기**: 2027년 하반기 국내 게임사 신입 채용
- **목표 직무**: Game Client Programmer / Game Security
- **현재 스택**: Unity (C#) 게임 프로젝트 진행 중
- **다음 스택**: Unreal Engine (C++) 확장 예정

---

## 목표 직무

| 직무 | 준비 방향 |
| --- | --- |
| **게임 클라이언트 프로그래머** | Unity/C#으로 플레이 가능한 게임을 완성하고, 구조·성능·디버깅 과정을 설명 가능하게 만든다. 이후 Unreal/C++로 확장한다. |
| **게임 보안** | 정보보안 전공을 바탕으로 클라이언트 변조, 패킷/메모리 조작, 치트 대응 등 게임 클라이언트 보안 관점을 함께 쌓는다. |

면접에서는 “무엇을 만들었는가”보다 **왜 그렇게 설계했는지**, **어떤 버그를 어떻게 고쳤는지**, **다시 같은 실수를 하지 않으려면 무엇을 남겼는지**를 이 저장소로 설명할 수 있게 유지합니다.

---

## 기술 스택

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-0E1128?style=flat-square&logo=unrealengine&logoColor=white)
![Information Security](https://img.shields.io/badge/Information%20Security-1F6FEB?style=flat-square)

| 구분 | 기술 | 상태 |
| --- | --- | --- |
| 언어 | C# | 사용 중 (Unity 프로젝트) |
| 엔진 | Unity | 현재 메인 엔진 |
| 언어 | C++ | Unreal 학습 예정 |
| 엔진 | Unreal Engine | 추후 확장 |
| 기반 | 정보보안 | 전공. 게임 보안 직무와 연결 |

---

## 저장소 폴더 가이드

| 경로 | 역할 | 언제 쓰나 |
| --- | --- | --- |
| [`devlog/`](./devlog/) | 개발 일지. 네이버 블로그 글처럼 하루/기능 단위로 기록 | 기능을 구현했거나 학습한 날 |
| [`troubleshooting/`](./troubleshooting/) | 버그·에러 해결 기록. 면접에서 그대로 말할 수 있는 형식 | 막혔던 문제를 해결한 뒤 |
| [`knowhow/`](./knowhow/) | 나만의 코딩 패턴, Unity/Unreal 팁, 보안·네트워크 노트 | 반복해서 쓰고 싶은 규칙이 생겼을 때 |
| [`.cursor/rules/`](./.cursor/rules/) | 개인 AI 코딩 비서 규칙. `knowhow/`와 `troubleshooting/`을 참고하게 함 | Cursor에서 코드를 작성·리뷰할 때 |

새 글을 쓸 때는 각 폴더의 `_TEMPLATE.md`를 복사해서 사용합니다.

---

## 최근 개발 일지

| 날짜 | 제목 | 요약 |
| --- | --- | --- |
| 2026-12-22 | [저장소 시작: 게임 개발 학습 로그를 열다](./devlog/2026-12-22-init.md) | `game_code`를 포트폴리오·개발일지·노하우 아카이브로 세팅 |

전체 목록과 작성 방법은 [`devlog/README.md`](./devlog/README.md)를 참고하세요.

---

## 최근 트러블슈팅

| 날짜 | 제목 | 핵심 원인 | 상태 |
| --- | --- | --- | --- |
| — | 아직 기록 없음 | Unity 프로젝트를 진행하며 해결한 버그를 [`troubleshooting/_TEMPLATE.md`](./troubleshooting/_TEMPLATE.md) 형식으로 추가 | 대기 |

작성 방법과 인덱스는 [`troubleshooting/README.md`](./troubleshooting/README.md)를 참고하세요.

---

## 포트폴리오 프로젝트

Unity 프로젝트가 구체화되면 아래 칸을 채워 면접용 쇼케이스로 사용합니다.

### 프로젝트 1 — Unity 게임 (진행 중)

| 항목 | 내용 |
| --- | --- |
| **제목** | _(Unity 프로젝트 제목을 적어 주세요)_ |
| **한 줄 소개** | _(장르, 핵심 플레이, 내가 맡은 범위를 한 줄로)_ |
| **기간** | 2026.12 ~ 진행 중 |
| **역할** | 클라이언트 프로그래밍 (개인 프로젝트) |
| **기술** | Unity, C# |
| **저장소 / 빌드** | _(GitHub 링크 또는 빌드 링크)_ |
| **데모 영상** | _(YouTube / 드라이브 링크)_ |
| **플레이 포인트** | _(핵심 루프 2~3줄)_ |

#### 아키텍처 노트

- **씬 / 시스템 구성**: _(예: GameManager, Player, Combat, UI 분리)_
- **핵심 설계 선택**: _(예: 이벤트 기반 UI 갱신, 오브젝트 풀링)_
- **성능 고려**: _(예: Update GC 할당 제거, GetComponent 캐싱)_
- **보안 관점**: _(예: 클라이언트 신뢰 범위, 치트에 취약한 값)_
- **관련 기록**:
  - 개발 일지: [`devlog/`](./devlog/)
  - 트러블슈팅: [`troubleshooting/`](./troubleshooting/)
  - 노하우: [`knowhow/unity-csharp-basics.md`](./knowhow/unity-csharp-basics.md)

### 프로젝트 2 — Unreal / C++ (예정)

Unity 프로젝트를 한 사이클 끝낸 뒤, 같은 기록 방식으로 Unreal/C++ 학습과 미니 프로젝트를 추가합니다.

---

## 이 저장소를 쓰는 방법

1. 기능을 구현하면 [`devlog/_TEMPLATE.md`](./devlog/_TEMPLATE.md)로 개발 일지를 남긴다.
2. 버그를 고치면 [`troubleshooting/_TEMPLATE.md`](./troubleshooting/_TEMPLATE.md)로 원인과 해결을 남긴다.
3. 반복해서 지킬 규칙은 [`knowhow/`](./knowhow/)에 짧게 정리한다.
4. Cursor는 [`.cursor/rules/game-dev-assistant.mdc`](./.cursor/rules/game-dev-assistant.mdc)를 따라 기존 노하우와 과거 버그를 먼저 확인한다.
5. 면접 전에는 README의 프로젝트 쇼케이스와 최근 트러블슈팅만 다시 읽어도 설명이 가능하게 유지한다.

---

## 연락

- GitHub: [tmdgh0031-create](https://github.com/tmdgh0031-create)
- 저장소: [game_code](https://github.com/tmdgh0031-create/game_code)
