## 개요

| 항목 | 내용 |
| --- | --- |
| 대상 독자 | 이 위키를 수정하는 LLM 에이전트와 시작 메뉴를 구현·유지보수하는 개발자 |
| 다루는 범위 | 게임 시작 메뉴의 씬 구조, BGM 정책, 튜토리얼 팝업, 시작 입력, 레이아웃, 상태 전이, 저장과 웹 대응, 검증 기준 |
| 기준 버전 | Unity 6.3 LTS (6000.3.20f1), GitHub Flavored Markdown(GFM), Unity Web 빌드 |
| 문체 | 해라체(~한다), 짧고 직접적인 문장 |

이 문서는 게임을 실행하면 처음 마주하는 시작 메뉴를 정의한다.
시작 메뉴는 별도의 씬으로 제공하고, 첫 사용자 입력 이후 BGM을 재생하며, 조작법·메커니즘·목표를 팝업으로 안내한 뒤 아무 곳이나 클릭해 게임을 시작한다.

## 화면 구성과 씬 구조

시작 메뉴는 별개의 씬 `StartMenu.unity`로 제공한다.
`File > Build Profiles`의 `Scene List`에 `StartMenu.unity`를 0번, `SampleScene.unity`를 1번으로 등록한다.
빌드 첫 진입 씬은 `StartMenu.unity`다.

씬 전환은 `SceneManager.LoadSceneAsync("SampleScene")`으로 수행한다.
동기 로드는 웹에서 프레임 정지를 유발하므로 사용하지 않는다.
`AudioService`와 `ScreenFadeController`는 `DontDestroyOnLoad`이므로 메뉴 씬에서 생성된 인스턴스를 그대로 재사용한다.

> [!NOTE]
> 현재 `EditorBuildSettings.asset:5`에는 `SampleScene.unity`만 등록되어 있다.
> 이 문서를 구현할 때 `StartMenu.unity`를 생성하고 `Scene List`에 추가한다.

메뉴 씬의 오브젝트 구성은 다음과 같다.

```text
StartMenu (Scene)
├── Main Camera (Solid Color, Culling Mask UI만)
├── AudioService (런타임에 없으면 RuntimeInitializeOnLoadMethod로 자동 생성)
├── ScreenFadeController (Canvas sortingOrder 1000)
└── Canvas_Menu (ScreenSpaceOverlay)
    ├── Background (Image, 전체 화면)
    ├── Title (TMP_Text)
    ├── TutorialPopup (Panel, 중앙)
    │   ├── PageContent
    │   ├── PrevButton / NextButton
    │   ├── PageIndicator (● ○ ○)
    │   └── CloseButton (X)
    ├── BottomHint (TMP_Text, "아무 곳이나 눌러서 시작하기")
    ├── Button_ReopenTutorial (Button, 좌하단)
    └── Slider_BGM (Slider, 우하단, Label + Value)
```

메뉴 카메라는 게임 카메라와 분리한다.
메뉴 배경은 단색 또는 정적 스프라이트 1장을 사용해 초기 다운로드 크기를 유지한다.

## BGM과 오디오 정책

### 재생 조건

BGM은 `AudioConfig.menuBgm`(`AudioConfig.cs:13`)을 사용해 루프 재생한다.
웹 빌드에서는 자동 재생이 차단되므로, 메뉴 진입 즉시 재생하지 않는다.
첫 사용자 제스처(좌클릭 또는 아무 키) 이후 `AudioService.PlayBGM(menuBgm, loop:true)`로 재생을 시작한다.

`AudioService.cs:247-268`의 `TryUnlockAudio`는 `Keyboard.anyKey` 또는 `Mouse.leftButton`을 감지해 `AudioListener.pause`를 해제한다.
메뉴 BGM도 이 게이트를 따른다.
팝업의 첫 페이지 넘김, 슬라이더 최초 조작, 아무 곳 클릭 중 어느 하나가 게이트를 통과시키면 BGM이 시작된다.

게임플레이 진입 시에는 `AudioService.PlayBGM(battleBgm)`으로 크로스페이드한다.
기본 페이드 시간은 `AudioService.cs:14` `0.3초`를 사용한다.
게임오버 진입 시에는 `GameOverController.cs:287`처럼 `StopBGM(0.3f)` 후 게임오버 BGM으로 교체한다.

### 볼륨

이 메뉴에서 노출하는 슬라이더는 **BGM 전용** 1개다.
범위는 `0~1`, 기본값은 `AudioConfig.cs:124` `0.8`을 사용한다.
슬라이더 값은 `AudioService.SetBgmVolume(v)`로 반영한다.
이 호출은 내부에서 `PlayerPrefs` 키 `Audio/BGM`에 저장하고 `PlayerPrefs.Save()`를 수행한다.

`AudioService.cs:15-18`에는 `Master/SFX/UI` 볼륨도 존재하지만, 시작 메뉴에서는 노출하지 않는다.
`Master`는 `1.0` 고정, `SFX`·`UI`는 `1.0` 고정으로 메뉴에서 변경하지 않는다.
전투 중 설정이 필요하면 일시정지 메뉴에서 확장한다.

저장은 `PlayerPrefs`를 사용한다.
브라우저 시크릿 모드나 데이터 삭제 시 저장이 소실될 수 있으므로, 영구 보존을 가정하지 않는다.
저장된 값이 없으면 `AudioConfig`의 초기값을 사용한다.

| 항목 | 키 | 기본값 | 반영 위치 |
| --- | --- | --- | --- |
| BGM 볼륨 | `Audio/BGM` | `0.8` | `AudioService.bgmVolume`, `bgmSource.volume = master * bgm` |

## 튜토리얼 팝업

### 표시 규칙

메뉴 씬 진입 시 팝업을 자동으로 표시한다.
팝업이 열려 있는 동안에는 뒤의 시작 입력과 슬라이더 외 영역 클릭을 차단한다.
팝업은 `TutorialPopup` 패널 하나에서 페이지를 교체하는 방식으로 구현한다.
한 페이지에 하나의 주제만 표시한다.

팝업 상태는 `PlayerPrefs` 키 `Tutorial/Seen`으로 기억한다.
처음 1회는 자동 표시하고, 이후에는 자동 표시하지 않는다.
닫은 뒤에는 `Button_ReopenTutorial`로 언제든 다시 열 수 있다.
`ESC`로 닫을 수도 있다.

### 페이지 구성

페이지는 3장으로 구성한다.
각 장의 내용은 `기획 요소 나열하기(조작).md`와 `게임 시스템 세부 기획(게임 핵심 순환).md`의 확정 규칙을 따른다.

| 페이지 | 제목 | 내용 | 참조 |
| --- | --- | --- | --- |
| 1 | 조작법 | 이동 `W/A/S/D`, 공격 `좌클릭`(이동 방향으로 공격), 회피 `Space`(이동 방향, 완벽 회피 시 시간 감속), 방어 `우클릭`, 처형 `F` | `기획 요소 나열하기(조작).md:23-29` |
| 2 | 게임 메커니즘 | 기절(체력 10% 이하 10초) → 처형 돌진(회피 거리 2배 이내, 가장 가까운 대상) → 처형 연출 2초 이내 무적 → 처형 보상(체력 25 회복, 영혼 충전 1단계) | `플레이어 세부 기획(처형).md:12-35,63-89` |
| 3 | 게임 목표 | 한 판은 사망까지 생존, 승리 조건 없음, 방 단위 생존 타이머 `30초 + 맵 인덱스*5초` 동안 5초마다 6마리 생성, 남은 적 전멸 시 문 개방 후 다음 맵 전이, 점수는 처치 100점+처형 50점 | `게임 시스템 세부 기획(게임 핵심 순환).md:25-50`, `게임 콘텐츠 세부 기획(점수).md:11-14` |

페이지마다 키 아이콘과 짧은 문장을 함께 표시한다.
이미지는 필요 시 `Assets/`의 정적 스프라이트 1장을 재사용하고, 신규 고해상도 이미지를 추가하지 않는다.

### 조작

| 입력 | 동작 |
| --- | --- |
| 좌클릭 / `Enter` / `Space` (다음 버튼 영역) | 다음 페이지로 이동. 마지막 페이지에서는 팝업 닫기 |
| `PrevButton` / `NextButton` 클릭 | 이전/다음 페이지로 이동 |
| `CloseButton` 클릭 / `ESC` | 팝업 닫기 |
| `Button_ReopenTutorial` 클릭 | 팝업 다시 열기(1페이지부터) |

팝업이 닫히면 `PlayerPrefs.SetInt("Tutorial/Seen", 1)`을 저장한다.
다음 메뉴 진입부터는 자동 팝업을 생략한다.

## 메인 인터랙션

### 기본 규칙

팝업이 닫힌 상태에서만 게임 시작 입력을 받는다.
시작 입력은 다음 두 요소를 제외한 모든 영역의 좌클릭으로 처리한다.

- `Slider_BGM`과 그 핸들 영역
- `Button_ReopenTutorial`

두 요소 위에서의 클릭·드래그는 슬라이더 조작 또는 팝업 재오픈으로만 처리하고, 게임 시작으로 해석하지 않는다.
슬라이더 드래그 중 마우스를 떼어도 시작하지 않는다.

팝업이 열려 있으면 시작 입력을 무시한다.
팝업 닫기 입력이 먼저 처리된다.

### 입력 매핑

| 입력 | 팝업 열림 | 팝업 닫힘 | 비고 |
| --- | --- | --- | --- |
| 좌클릭(슬라이더/재오픈 버튼 외) | 무시 | 게임 시작 | 웹 포커스 확보용 첫 클릭과 겸용 |
| 좌클릭(슬라이더 위) | 슬라이더 조작 | 슬라이더 조작 | 드래그 중 시작 금지 |
| 좌클릭(재오픈 버튼 위) | 팝업 페이지 리셋 | 팝업 열기 | - |
| `Enter` / `Space` | 다음 페이지 / 닫기 | 게임 시작 | `유니티를 활용한 웹 게임 개발하는 법.md:53`의 `ESC` 유일 입력 금지 규칙을 따름 |
| `ESC` | 팝업 닫기 | 무시 | 메뉴에서 게임 종료를 수행하지 않음. 웹에서 `ESC`는 전체화면 해제와 충돌한다 |

> [!IMPORTANT]
> `ESC`를 게임 시작 입력으로 사용하지 않는다.
> 브라우저가 전체화면 해제에 사용하므로 유일한 필수 입력으로 삼지 않는다.

### 하단 안내 문구

`BottomHint`에 `아무 곳이나 눌러서 시작하기`를 표시한다.
팝업이 닫힌 상태에서만 표시하고, 팝업이 열려 있으면 숨긴다.
글자는 중앙 하단 앵커에 배치하고, `CanvasGroup` 알파를 `0.4 ↔ 1.0`으로 `1.2초` 주기로 펄스한다.
클릭 가능함을 전달하는 시각적 피드백이며, 실제 클릭 판정은 위 규칙을 따른다.

## 레이아웃과 반응형

`Canvas_Menu`는 `ScreenSpaceOverlay`로 설정한다.
`CanvasScaler`는 `Scale With Screen Size`, 참조 해상도 `1920 x 1080`, `Match 0.5`로 설정한다.
`UI 구현(플레이어 HUD).md:27-28`의 HUD 캔버스와 동일한 규칙을 따른다.

| 오브젝트 | 앵커 | 위치 | 크기 |
| --- | --- | --- | --- |
| `Title` | 상단 중앙 `(0.5, 1)` | `(0, -80)` | 폰트 64, TMP |
| `TutorialPopup` | 중앙 `(0.5, 0.5)` | `(0, 0)` | `800 x 500`, 라운드 패널 |
| `BottomHint` | 하단 중앙 `(0.5, 0)` | `(0, 40)` | 폰트 28 |
| `Button_ReopenTutorial` | 좌하단 `(0, 0)` | `(24, 24)` | `180 x 48` |
| `Slider_BGM` | 우하단 `(1, 0)` | `(-24, 24)` | `240 x 24`, 핸들 `20 x 20` |

모든 텍스트는 `TextMeshPro`를 사용한다.
`TMP Essentials` 리소스를 프로젝트에 포함한다.
16:9, 21:9, 4:3에서 모두 핵심 UI가 잘리지 않는지 확인한다.
메뉴 배경은 `Background`가 전체를 덮으므로 카메라 클램프는 적용하지 않는다.

## 상태 전이와 연출

### 흐름도

```mermaid
flowchart TD
    A["StartMenu 진입\nScene List 0번"] --> B["팝업 자동 표시\nTutorial/Seen 없으면"]
    B --> C{"첫 제스처 발생?"}
    C -- "좌클릭/키 입력" --> D["AudioUnlock\nBGM 재생 시작\nmenuBgm loop"]
    C -- "없음" --> C
    D --> E["팝업 네비게이션\n1→2→3→닫기"]
    E --> F["대기 상태\nBottomHint 펄스\n슬라이더/재오픈만 활성"]
    F --> G{"시작 입력?"}
    G -- "슬라이더/재오픈 클릭" --> F
    G -- "팝업 열림 중 클릭" --> H["팝업 닫기 우선"]
    H --> F
    G -- "빈 영역 좌클릭/Enter/Space" --> I["입력 차단\nScreenFade FadeOut 0.3초"]
    I --> J["BGM 크로스페이드\nmenuBgm → battleBgm"]
    J --> K["LoadSceneAsync SampleScene\nMapGenerator 재생성"]
    K --> L["생존 타이머 시작\n30초 + 맵 인덱스*5초"]
```

팝업이 닫힌 뒤 시작 입력을 받기 전까지는 어떤 씬 전환도 수행하지 않는다.
시작 입력 직후에는 모든 UI 입력을 차단하고 `ScreenFadeController.FadeOutIn`으로 페이드한다.
페이드 아웃이 끝난 시점에 `SampleScene`을 로드한다.

### 실패 처리

씬 로드가 실패하면 페이드를 `FadeIn`으로 복구하고 대기 상태로 복귀한다.
콘솔에 오류를 출력하고 재시도를 허용한다.
웹에서는 `index.html`을 직접 더블 클릭해 실행하지 않고, `python3 -m http.server` 또는 HTTPS 호스팅에서 테스트한다.

## 저장과 웹 대응

| 항목 | 규칙 |
| --- | --- |
| BGM 볼륨 | `PlayerPrefs` `Audio/BGM`에 저장. 시크릿 모드에서는 소실될 수 있음 |
| 튜토리얼 열람 | `PlayerPrefs` `Tutorial/Seen`에 저장. 삭제 시 다시 자동 표시 |
| 포커스 | 브라우저 포커스를 잃으면 `AudioListener.pause`는 `AudioService.cs:127`에서 관리. 복귀 시 입력 상태를 초기화하고 팝업·슬라이더 상태를 유지 |
| 오디오 | 첫 입력 전 재생을 가정하지 않음. `에셋들(사운드).md:14-15`의 웹 재생 정책을 따름 |
| 전체화면 | `ESC`로 전체화면을 해제해도 메뉴가 닫히지 않게 처리 |

## 인스펙터 변수와 구현 경계

### 신규 파일

| 경로 | 역할 |
| --- | --- |
| `Assets/Scenes/StartMenu.unity` | 시작 메뉴 전용 씬 |
| `Assets/Scripts/UI/StartMenuController.cs` | 시작 입력, 슬라이더 바인딩, 씬 전이, 포커스 처리 |
| `Assets/Scripts/UI/TutorialPopupController.cs` | 3페이지 교체, 인디케이터, 열림/닫힘, `Tutorial/Seen` 저장 |
| `Assets/ScriptableObjects/UI/TutorialPages.asset` (선택) | 3페이지 제목·본문·아이콘 데이터 (없으면 코드 상수) |

### StartMenuController 노출 변수

| 변수 | 타입 | 설명 |
| --- | --- | --- |
| `bgmSlider` | `Slider` | BGM 볼륨 슬라이더 참조 |
| `reopenButton` | `Button` | 설명창 다시 열기 버튼 참조 |
| `bottomHint` | `TMP_Text` | 하단 안내 문구 참조 |
| `tutorialPopup` | `TutorialPopupController` | 팝업 컨트롤러 참조 |
| `fadeDuration` | `float` | 페이드 시간, 기본 `0.3` |
| `hintPulseDuration` | `float` | 하단 문구 펄스 주기, 기본 `1.2` |

### TutorialPopupController 노출 변수

| 변수 | 타입 | 설명 |
| --- | --- | --- |
| `pages` | `string[]` 또는 `TutorialPage[]` | 3페이지 데이터 |
| `pageText` | `TMP_Text` | 본문 텍스트 |
| `pageIndicator` | `Image[]` | 페이지 인디케이터 3개 |
| `prevButton` / `nextButton` | `Button` | 이전/다음 버튼 |

### 수정하지 않는 파일

- `Assets/Scripts/Audio/AudioService.cs` — 4버스·게이트·저장 로직 유지
- `Assets/ScriptableObjects/AudioConfig.asset` — 클립·기본 볼륨 유지
- `Assets/Scripts/Player/PlayerMoveController.cs`, `Assets/Scripts/Enemy/EnemyStateMachine.cs` — 전투 로직 유지

## 검증 항목

- [ ] `Build Profiles`에 `StartMenu` 0번, `SampleScene` 1번이 등록되어 있다.
- [ ] 메뉴 진입 직후에는 BGM이 무음이고, 첫 좌클릭 또는 키 입력 후 `menuBgm`이 루프 재생된다.
- [ ] BGM 슬라이더가 `0~1`에서 동작하고, 값을 바꾸면 즉시 음량이 바뀌며 새로고침 후에도 유지된다.
- [ ] 첫 진입 시 팝업이 자동으로 열리고 3페이지가 순서대로 표시된다.
- [ ] 팝업이 열려 있을 때 빈 영역을 클릭해도 게임이 시작되지 않고 팝업만 닫힌다.
- [ ] 팝업이 닫힌 뒤 슬라이더를 드래그해도 게임이 시작되지 않는다.
- [ ] 팝업이 닫힌 뒤 빈 영역을 좌클릭하거나 `Enter`/`Space`를 누르면 페이드 후 `SampleScene`으로 전이된다.
- [ ] 하단 `아무 곳이나 눌러서 시작하기`가 팝업 닫힘 상태에서만 펄스하며 표시된다.
- [ ] `ESC`로 팝업이 닫히고, 팝업이 닫힌 상태에서 `ESC`를 눌러도 메뉴가 닫히거나 게임이 시작되지 않는다.
- [ ] 16:9, 21:9, 4:3에서 타이틀·팝업·슬라이더·재오픈 버튼이 잘리지 않는다.
- [ ] 브라우저 탭을 바꿨다가 복귀해도 슬라이더 값과 팝업 상태가 유지되고 입력이 정상 동작한다.
- [ ] WebGL Development Build의 브라우저 콘솔에 오류가 없고, 페이드·크로스페이드가 끊김 없이 동작한다.

## 관련 링크

- [[UI 구현(플레이어 HUD)]] — HUD 캔버스 스케일러와 앵커 규칙
- [[에셋들(사운드)]] — 메뉴/전투 BGM 선정과 크로스페이드 정책
- [[게임 시스템 세부 기획(게임 핵심 순환)]] — 방 생존 타이머와 문 개방 규칙
- [[플레이어 세부 기획(처형)]] — 기절·처형 거리·보상 규칙
- [[게임 콘텐츠 세부 기획(점수)]] — 처치·처형 점수 규칙
- [[기획 요소 나열하기(조작)]] — 조작 키 매핑
- [[유니티를 활용한 웹 게임 개발하는 법]] — WebGL 입력·오디오·포커스 제약
- [[유니티 웹 게임 개발 사례]] — 웹 성능 예산과 검증 항목
