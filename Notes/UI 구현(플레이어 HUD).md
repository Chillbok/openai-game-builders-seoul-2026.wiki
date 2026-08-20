# UI 구현(플레이어 HUD)

## 개요

| 항목 | 내용 |
| --- | --- |
| 대상 독자 | 이 위키를 수정하는 LLM 에이전트와 HUD를 유지보수하는 개발자 |
| 다루는 범위 | 플레이어 HUD의 구조, 배치 방식과 상태 갱신 방식 |
| 기준 버전 | Unity 6.3 LTS, GitHub Flavored Markdown(GFM) |
| 문체 | 해라체(~한다), 짧고 직접적인 문장 |

## HUD 구성 개요

플레이어 HUD는 화면 공간 HUD와 월드 공간 HUD 두 종류로 나뉜다.

| 구분 | 캔버스 | 표시 내용 | 위치 |
| --- | --- | --- | --- |
| 화면 공간 HUD | `/UI` | 체력바와 영혼 충전 | 화면 좌상단 고정 |
| 월드 공간 HUD | `/Player/PlayerHUD` | 회피 충전 슬롯 3칸 | 플레이어 주변 부착 |

두 HUD 모두 상태를 직접 읽지 않고 `PlayerStatController`의 C# 이벤트를 구독해 화면을 갱신한다.

## 화면 공간 HUD

화면 공간 HUD는 `SampleScene`의 `UI` 캔버스 아래에 만든다.

`UI` 캔버스는 ScreenSpaceOverlay로 설정한다.
CanvasScaler는 ScaleWithScreenSize, 참조 해상도 `1920 x 1080`, 크기 매칭 `0.5`로 설정한다.

구조는 다음과 같다.

```text
UI (Canvas)
├── HP
│   ├── Background
│   ├── Fill
│   └── HPText
└── SoulCharge
    ├── Pip1 ~ Pip4
    └── ProgressText
```

화면 공간 HUD는 좌상단 앵커 `(0, 1)`에 고정한다.

| 오브젝트 | 앵커 위치 |
| --- | --- |
| `HP` | `(24, -24)` |
| `SoulCharge` | `(24, -84)` |

두 요소는 같은 앵커에 세로로 배치해 화면 비율이 바뀌어도 좌상단에 유지된다.

HP `Fill`은 현재 체력 비율만큼 채운다.
HP `HPText`는 `현재 체력 / 최대 체력`을 표시한다.
SoulCharge `ProgressText`는 영혼 충전 최대 단계에서 `MAX`를, 아니면 `처치 누적 수 / 요구 처치 수`를 표시한다.

## 월드 공간 HUD

월드 공간 HUD는 `PlayerHUD.prefab`으로 만든 World Space Canvas다.
`Player.prefab`에 프리팹 인스턴스로 중첩해 플레이어에 붙인다.

회피 충전 슬롯은 `DodgeSlot1`부터 `DodgeSlot3`까지 3개 이미지로 구성한다.

각 슬롯은 크기가 `20 x 20`이고 X축으로 다음 위치에 배치한다.

| 오브젝트 | X 위치 |
| --- | --- |
| `DodgeSlot1` | `-28` |
| `DodgeSlot2` | `0` |
| `DodgeSlot3` | `28` |

회피 슬롯은 플레이어 주변 월드 좌표에 고정되므로 카메라 추종 없이도 플레이어를 따라다닌다.

## 상태 갱신 방식

`PlayerScreenHUDController`와 `PlayerHUDController`는 `PlayerStatController`의 이벤트를 구독한다.
`Start()`에서 구독하고 즉시 초기 상태로 한 번 그린 다음, 이후 이벤트가 발생할 때만 갱신한다.

| 이벤트 | 구독하는 HUD | 갱신 내용 |
| --- | --- | --- |
| `CurrentHPChanged` | 화면 공간 HUD | HP Fill 채움량과 `현재/최대` 텍스트 |
| `SoulChargeStageChanged` | 화면 공간 HUD | 핍 색상과 진행 텍스트 |
| `NormalKillCountChanged` | 화면 공간 HUD | 진행 텍스트 |
| `CurrentDodgeCountChanged` | 월드 공간 HUD | 회피 슬롯 3칸 색상 |

핍과 슬롯은 사용 가능한 상태에서 흰색, 소진된 상태에서 반투명 흰색으로 표시한다.
할당되지 않은 참조는 null 검사 후 건너뛰므로 일부 UI만 연결해도 안전하게 동작한다.

## 텍스트 렌더링

`HPText`와 `ProgressText`는 TextMeshPro(`TMP_Text`) 컴포넌트를 사용한다.
텍스트 렌더링에 필요한 TMP Essentials 리소스(폰트, 쉐이더, TMP Settings)를 프로젝트에 함께 포함한다.

## 구현 검증

플레이 모드에서 초기 상태 갱신을 확인한다.

- 체력이 `100 / 100`으로 표시되고 HP Fill이 가득 찬다.
- 회피 슬롯 3칸이 모두 사용 가능 상태로 표시된다.
- 영혼 충전은 0단계이고 진행도가 `0 / 4`로 표시된다.

여러 화면 비율에서 배치를 확인한다.

- 화면 공간 HUD는 좌상단 앵커 고정이라 4:3과 울트라와이드에서 화면 밖으로 나가지 않는다.
- 월드 공간 HUD는 플레이어 위치를 따라다니므로 화면 밀리는 문제가 없다.

## 관련 링크

- [플레이어 세부 기획(영혼 충전)](플레이어%20세부%20기획(영혼%20충전).md)
- [플레이어 세부 기획(회피)](플레이어%20세부%20기획(회피).md)