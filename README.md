# CookieRun

Unity를 활용한 2D 러닝 게임 학습 프로젝트입니다. 플레이어 조작, 반복되는 맵, 오브젝트 재사용 및 게임 진행 상태를 구현하는 데 초점을 맞췄습니다.

## 개발 환경

- Unity 6000.3.26f1 / C#
- Rigidbody2D, Collider2D, Animator, TextMesh Pro

## 핵심 구현

| 기능 | 구현 내용 |
| --- | --- |
| 플레이어 조작 | 점프, 공중 추가 점프, 슬라이드 및 콜라이더 크기 변경 |
| 맵 순환 | 배경 스크롤과 플랫폼 반복 배치 |
| 플랫폼 재사용 | 초기 생성한 플랫폼 배열을 순환하며 활성화 및 위치 갱신 |
| 코인 | 충돌 시 점수 증가, 체력 회복 및 비활성화 |
| 체력 및 게임 종료 | 시간에 따른 체력 감소, 장애물 피해, 낙하 복귀, 게임오버 및 씬 재시작 |

## 주요 코드

| 코드 | 역할 |
| --- | --- |
| [PlayerController](./CookieRun/Assets/Scripts/PlayerController.cs) | 입력, 물리 및 애니메이션 |
| [GameManager](./CookieRun/Assets/Scripts/GameManager.cs) | 점수, 체력, 게임 진행 |
| [PlatformSpawner](./CookieRun/Assets/Scripts/Platforms/PlatformSpawner.cs) | 플랫폼 생성 및 재사용 |
| [Map](./CookieRun/Assets/Scripts/Map/) | 배경과 오브젝트 스크롤 |
| [Coin](./CookieRun/Assets/Scripts/Coin.cs) | 코인 충돌 처리 |

## 실행 및 조작

Unity Hub에서 `CookieRun/` 폴더를 프로젝트로 추가하고 `Assets/Scenes/CookieRun.unity`를 엽니다.

- Space: 점프 / 게임오버 후 재시작
- Left Shift: 지면에서 슬라이드

## 외부 리소스

학습용 프로젝트에 포함된 그래픽, 음원 및 폰트는 각 원저작자의 권리에 따릅니다. 개별 리소스의 원본 출처와 재배포 조건은 아직 모두 확인되지 않았습니다. 이 문서는 외부 리소스의 재사용 권한을 부여하지 않습니다.

현재 소스 기준으로 기능을 정리했으며 별도의 실행 검증이나 배포 빌드는 포함하지 않습니다.
