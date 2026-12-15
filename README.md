# PIRATE DEFENSE

TCP/IP로 최대 5명이 함께 플레이하며 공격·수리·낚시와 공동 상점을 이용하는 실시간 협동 디펜스 게임입니다. 바다 3단계와 섬 3단계의 적·보스를 상대합니다.

| 구분 | 내용 |
| --- | --- |
| 기간·인원 | 2026.09.14 ~ 09.17 · 5명 |
| 내 역할 | **적 캐릭터·적 공격 패턴·스테이지·피해 처리 시스템** |
| 기술 | C++, SFML 3.1.0, TCP/IP, Visual Studio 2022 |
| 시연 | [시연영상 보기·다운로드](https://github.com/jinkyu1452-cmd/pirate-defense/releases/download/demo-v1/demo.mp4) |
| 발표 | [발표자료](https://github.com/jinkyu1452-cmd/pirate-defense/releases/download/demo-v1/presentation.pptx) |

## 내가 구현한 부분

- 적 캐릭터와 적의 공격 패턴을 구현했습니다.
- 스테이지 진행 및 단계별 적·보스 전투 로직을 구현했습니다.
- 공격에 따른 피해 처리 시스템을 구현했습니다.
- C++와 SFML을 사용해 담당 기능의 로직·그래픽 구현에 참여했습니다.

담당 근거는 [팀 역할 분담표](docs/role-assignment.png)입니다. 관련 코드의 진입점은 [Game.hpp](Game.hpp)의 `Enemy`·`Boss`·`Game` 및 스테이지 전환 처리이며, 화면 출력은 [Render.hpp](Render.hpp)와 연결됩니다. 이 통합 파일에는 팀원 코드도 포함됩니다.

## 팀 전체 기능과 역할 구분

네트워크 연결·전체 통합, 상점·아이템·플레이어 공격, 플레이어 캐릭터·HP·낚시 등은 팀 공동 결과물입니다. 네트워크 전체를 본인 단독 구현으로 표기하지 않습니다.

## 실행 방법

1. Visual Studio 2022의 C++ 데스크톱 개발 도구(v143)와 SFML 3.1.0을 준비합니다.
2. [PirateDefense.sln](PirateDefense.sln)을 열고 `Release / x64`를 선택합니다.
3. [프로젝트 설정](PirateDefense.vcxproj)의 SFML include·lib 경로를 본인 설치 경로에 맞춥니다. 제공 설정은 `C:\SFML\SFML-3.1.0` 기준입니다.
4. 필요한 SFML 런타임 DLL과 `assets`를 실행 파일 옆에 두고, 작업 디렉터리를 `assets`가 있는 프로젝트 루트로 설정합니다.
5. 멀티플레이는 호스트·참가자 연결 및 방화벽 설정이 필요합니다.

## 공개본과 확인 범위

게임 소스·리소스·[SFML 고지](SFML-license.md)를 보존하고, 빌드 결과·캐시를 제외했습니다. 제공 시연영상과 소스는 당시 제출 자료이며, 이번 정리에서 C++ 빌드나 여러 PC 간 실시간 플레이를 재검증하지 않았습니다. [기존 실행 안내](README.original.md)도 함께 보존했습니다.

## 다른 프로젝트

[C# 굿즈샵 키오스크](https://github.com/jinkyu1452-cmd/csharp-goods-kiosk) · [AI 이미지 편집 프로그램](https://github.com/jinkyu1452-cmd/ai-image-editor) · [원격근무 업무처리 시스템](https://github.com/jinkyu1452-cmd/remote-work-management) · [라즈베리파이 무인 주차 정산·차단기 제어](https://github.com/jinkyu1452-cmd/raspberrypi-parking-system) · [웨이퍼 모형 검사·분류 자동화 라인](https://github.com/jinkyu1452-cmd/wafer-inspection-automation)

[소스·기여 안내](SOURCE_NOTICE.md)
