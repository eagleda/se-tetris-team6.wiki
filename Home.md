# SE Tetris Team 6 — 프로젝트 위키

본 문서는 SE Tetris Team 6 프로젝트의 전체 구조, 게임 설명, 플레이 기능을 안내합니다.

---

## 프로젝트 개요

**SE Tetris Team 6**은 Java/Swing 기반의 테트리스 게임으로, 싱글 플레이와 멀티플레이를 모두 지원합니다.

- **프로젝트명**: SE Tetris Team 6
- **지원 플랫폼**: Windows 10 이상, macOS 10.14 이상
- **개발 환경**: Java 1.8+, Gradle 빌드 시스템
- **실행 방법**: `gradlew.bat run` (Windows) 또는 실행 파일 더블클릭

---

## 프로젝트 구조

### 핵심 아키텍처

```
app/src/main/java/tetris/
├── App.java
├── concurrent/
│   ├── GameEvent.java
│   ├── GameEventListener.java
│   ├── GameThread.java
│   ├── NetworkManager.java
│   ├── NetworkStats.java
│   └── NetworkThread.java
├── controller/
│   ├── GameController.java
│   ├── GameOverController.java
│   ├── ScoreController.java
│   └── SettingController.java
├── data/
│   ├── leaderboard/
│   │   ├── InMemoryLeaderboardRepository.java
│   │   └── PreferencesLeaderboardRepository.java
│   ├── score/
│   │   ├── InMemoryScoreRepository.java
│   │   └── ScoreEntity.java
│   └── setting/
│       └── PreferencesSettingRepository.java
├── domain/
│   ├── BlockGenerator.java
│   ├── BlockKind.java
│   ├── BlockShape.java
│   ├── Board.java
│   ├── GameDifficulty.java
│   ├── GameMode.java
│   ├── GameModel.java
│   ├── RandomBlockGenerator.java
│   ├── ShapeView.java
│   ├── block/
│   │   └── BlockLike.java
│   ├── engine/
│   │   └── GameplayEngine.java
│   ├── handler/
│   │   ├── AbstractGameHandler.java
│   │   ├── GameHandler.java
│   │   ├── GameOverHandler.java
│   │   ├── GamePlayHandler.java
│   │   ├── MenuHandler.java
│   │   ├── NameInputHandler.java
│   │   ├── PausedHandler.java
│   │   ├── ScoreboardHandler.java
│   │   └── SettingsHandler.java
│   ├── item/
│   │   ├── ItemBehavior.java
│   │   ├── ItemContext.java
│   │   ├── ItemContextImpl.java
│   │   ├── ItemManager.java
│   │   ├── ItemType.java
│   │   ├── behavior/
│   │   │   ├── BombBehavior.java
│   │   │   ├── DoubleScoreBehavior.java
│   │   │   ├── LineClearBehavior.java
│   │   │   ├── TimeSlowBehavior.java
│   │   │   └── WeightBehavior.java
│   │   └── model/
│   │       └── ItemBlockModel.java
│   ├── leaderboard/
│   │   ├── LeaderboardEntry.java
│   │   ├── LeaderboardRepository.java
│   │   └── LeaderboardResult.java
│   ├── model/
│   │   ├── Block.java
│   │   ├── GameClock.java
│   │   ├── GameState.java
│   │   └── InputState.java
│   ├── score/
│   │   ├── Score.java
│   │   ├── ScoreRepository.java
│   │   └── ScoreRuleEngine.java
│   └── setting/
│       ├── Setting.java
│       ├── SettingRepository.java
│       └── SettingService.java
├── infrastructure/
│   └── GameModelFactory.java
├── multiplayer/
│   ├── controller/
│   │   ├── LocalMultiPlayerController.java
│   │   └── NetworkMultiPlayerController.java
│   ├── handler/
│   │   ├── LocalMultiplayerHandler.java
│   │   ├── MultiplayerHandler.java
│   │   ├── NetworkedMultiplayerHandler.java
│   │   └── NetworkedMultiplayerHandler.java.rej
│   ├── model/
│   │   ├── AttackLine.java
│   │   ├── Cell.java
│   │   ├── LockedPieceSnapshot.java
│   │   ├── MultiPlayerGame.java
│   │   ├── PendingAttackBuffer.java
│   │   ├── PlayerState.java
│   │   └── VersusRules.java
│   └── session/
│       ├── LocalMultiplayerSession.java
│       ├── MultiplayerSessionFactory.java
│       └── NetworkMultiplayerSession.java
├── network/
│   ├── GameDataListener.java
│   ├── GameEventListener.java
│   ├── INetworkThreadCallback.java
│   ├── NetworkEventListener.java
│   ├── NetworkManager.java
│   ├── NetworkMode.java
│   ├── client/
│   │   ├── ClientHandler.java
│   │   ├── GameClient.java
│   │   └── GameStateListener.java
│   ├── protocol/
│   │   ├── AttackLine.java
│   │   ├── GameMessage.java
│   │   ├── GameSnapshot.java
│   │   ├── InputType.java
│   │   ├── MessageType.java
│   │   ├── NetworkProtocol.java
│   │   └── PlayerInput.java
│   └── server/
│       ├── GameServer.java
│       ├── ServerHandler.java
│       └── ServerStatus.java
├── util/
│   └── KeyMapper.java
└── view/
    ├── EmptySpace.java
    ├── MainPanel.java
    ├── NetworkStatusOverlay.java
    ├── PausePanel.java
    ├── PvPGameRenderer.java
    ├── ScoreboardPanel.java
    ├── ScoreView.java
    ├── SettingPanel.java
    ├── TetrisFrame.java
    ├── TetrisFrame.java.rej
    ├── GameComponent/
    │   ├── AttackQueuePanel.java
    │   ├── GameOverPanel.java
    │   ├── GamePanel.java
    │   ├── GamePanelImpl.java
    │   ├── LocalPlayerPanel.java
    │   ├── MultiGameLayout.java
    │   ├── NetworkMultiGameLayout.java
    │   ├── NextBlockPanel.java
    │   ├── RemotePlayerPanel.java
    │   ├── ScorePanel.java
    │   ├── SingleGameLayout.java
    │   └── TimerPanel.java
    ├── palette/
    │   └── ColorPaletteProvider.java
    └── ScoreboardComponent/
        ├── ItemModePanel.java
        └── StandardModePanel.java
```

### 주요 계층별 역할

#### 1. Domain 계층 (핵심 비즈니스 로직)
- **게임 상태 관리**: GameModel, Board, Block
- **블록 생성**: BlockGenerator (RWS 알고리즘), RandomBlockGenerator
- **점수 시스템**: ScoreRuleEngine (하강 +1점, 라인 클리어 100~800점, 비활성 페널티 -10점)
- **아이템 시스템**: ItemManager + 5가지 ItemBehavior 구현체
  - LineClearBehavior: 해당 줄 즉시 삭제
  - WeightBehavior: 즉시 하강 및 하단 블록 제거
  - DoubleScoreBehavior: 10초간 점수 2배
  - TimeSlowBehavior: 15초간 낙하 속도 감소
  - BombBehavior: 3×3 영역 블록 파괴
- **게임 엔진**: GameplayEngine (틱, 충돌 감지, 라인 클리어, 중력 처리)
- **상태별 핸들러**: 메뉴, 플레이, 일시정지, 게임오버, 설정, 스코어보드

#### 2. Controller 계층 (흐름 제어)
- **입력 처리**: 키보드 입력 → 게임 모델 업데이트
- **게임 흐름**: 화면 전환, 상태 관리 (GameController)
- **설정 관리**: SettingController (난이도, 키 바인딩, 색맹 모드 적용)
- **게임오버 처리**: GameOverController (이름 입력, 스코어 저장)
- **점수 관리**: ScoreController (실시간 점수 업데이트)

#### 3. View 계층 (UI 렌더링)
- **메인 프레임**: TetrisFrame (화면 전환 관리, 레이어드 패널)
- **게임 레이아웃**: 
  - SingleGameLayout: 싱글 플레이 화면
  - MultiGameLayout: 로컬 멀티플레이 화면 (좌우 분할)
  - NetworkMultiGameLayout: 네트워크 멀티플레이 화면
- **게임 컴포넌트**: 
  - GamePanel: 보드 렌더링
  - NextBlockPanel: 다음 블록 미리보기
  - ScorePanel: 실시간 점수 표시
  - TimerPanel: 게임 시간 표시
  - AttackQueuePanel: 공격 라인 대기 큐 표시
  - GameOverPanel: 게임 오버 오버레이
- **스코어보드**: StandardModePanel, ItemModePanel (모드별 리더보드)
- **색상 팔레트**: ColorPaletteProvider (일반 모드 / 색맹 모드)

#### 4. Multiplayer 계층 (멀티플레이)
- **세션 관리**: 
  - LocalMultiplayerSession: 로컬 2인 게임 세션
  - NetworkMultiplayerSession: 네트워크 P2P 세션
  - MultiplayerSessionFactory: 세션 생성 팩토리
- **게임 동기화**: MultiPlayerGame (양쪽 플레이어 상태 관리)
- **공격 시스템**: 
  - AttackLine: 공격 라인 모델
  - PendingAttackBuffer: 공격 대기 큐 (최대 10줄)
  - VersusRules: 공격 라인 계산 (2줄→1줄, 3줄→2줄, 4줄→4줄)
- **플레이어 상태**: PlayerState (개별 플레이어 게임 상태)

#### 5. Network 계층 (네트워크 통신)
- **서버/클라이언트**: 
  - GameServer: 호스트 역할, 클라이언트 연결 수락
  - GameClient: 클라이언트 역할, 서버 연결
- **프로토콜**: 
  - MessageType: PLAYER_INPUT, ATTACK_LINES, GAME_START, GAME_END, DISCONNECT, PING, PONG
  - GameMessage: JSON 직렬화 메시지
  - PlayerInput: 플레이어 입력 전송
  - GameSnapshot: 게임 상태 스냅샷
- **연결 관리**: 
  - NetworkManager: 연결 상태 관리
  - ServerHandler/ClientHandler: 메시지 송수신 처리
  - ServerStatus: 서버 상태 (IDLE, WAITING, CONNECTED, IN_GAME)

#### 6. Data 계층 (영속성)
- **점수 저장**: InMemoryScoreRepository (메모리 기반)
- **리더보드**: 
  - InMemoryLeaderboardRepository: 메모리 기반
  - PreferencesLeaderboardRepository: 파일 저장 (영구 보존)
- **설정 저장**: PreferencesSettingRepository (settings.json 파일)
- **데이터 모델**: ScoreEntity, LeaderboardEntry

#### 7. Concurrent 계층 (동시성)
- **게임 스레드**: GameThread (60 FPS 게임 루프)
- **네트워크 스레드**: NetworkThread (비동기 메시지 송수신)
- **이벤트 시스템**: GameEvent, GameEventListener (게임 이벤트 전파)
- **네트워크 통계**: NetworkStats (Ping, 지연 시간 측정)

#### 8. Infrastructure 계층
- **팩토리**: GameModelFactory (게임 모델 생성, 난이도/모드 설정)

#### 9. Util 계층
- **키 매핑**: KeyMapper (키 바인딩 유틸리티)

---

## 게임 설명

### 기본 게임 규칙

- **보드**: 20줄 × 10칸 그리드
- **블록**: 7종 테트로미노 (I, O, T, S, Z, J, L)
- **목표**: 블록을 쌓아 가로줄을 완성하여 점수 획득
- **게임 오버**: 블록을 더 이상 쌓을 수 없을 때

### 블록 종류 (Tetromino)

게임은 7가지 테트로미노 블록을 사용하며, 각 블록은 고유한 색상과 형태를 가집니다.

#### I-블록 (하늘색)
```
■ ■ ■ ■
```
- 4칸 일자형, 4줄 클리어(테트리스)에 유리

#### O-블록 (노란색)
```
■ ■
■ ■
```
- 2×2 정사각형, 회전 불필요

#### T-블록 (보라색)
```
  ■
■ ■ ■
```
- T자형, 다양한 배치 가능

#### S-블록 (초록색)
```
  ■ ■
■ ■
```
- Z의 반대 형태

#### Z-블록 (빨간색)
```
■ ■
  ■ ■
```
- S의 반대 형태

#### J-블록 (파란색)
```
■
■ ■ ■
```
- L의 반대 형태

#### L-블록 (주황색)
```
    ■
■ ■ ■
```
- J의 반대 형태

### 블록 생성 알고리즘 (RWS)

**Roulette Wheel Selection (RWS)** 알고리즘을 사용하여 가중치 기반 블록 생성을 구현합니다.

- **기본 원리**: 각 블록에 가중치를 부여하고, 가중치에 비례하여 블록 선택
- **난이도별 가중치 조정**:
  - **Easy**: I-블록 가중치 +20% (초보자 지원)
  - **Normal**: 모든 블록 동일 가중치
  - **Hard**: I-블록 가중치 -20% (난이도 증가)
- **구현 방식**: 누적 가중치 합 기반 무작위 인덱싱
- **테스트**: 1,000회 이상 샘플링으로 분포 검증 (±5% 오차 허용)

**참고 문헌**:
- [Wikipedia - Fitness Proportionate Selection](https://en.wikipedia.org/wiki/Fitness_proportionate_selection)
- Lipowski & Lipowska (2012): Roulette-wheel selection via stochastic acceptance

### 점수 시스템

- **하강 점수**: 블록이 1칸 내려갈 때마다 +1점 (자동/수동 모두 적용)
- **라인 클리어**: 동시 삭제 줄 수에 따라 보너스
  - 1줄: 100점
  - 2줄: 300점
  - 3줄: 500점
  - 4줄: 800점 (테트리스)
- **하드 드롭**: 즉시 낙하 시 낙하 거리만큼 추가 점수
- **비활성 페널티**: 2초/5초 간격으로 입력이 없으면 -10점 감소
- **아이템 모드**: DoubleScore 아이템 사용 시 10초간 모든 점수 2배

### 조작 방법

- **이동**: 좌/우 방향키
- **회전**: 위 방향키 (시계방향 90도)
- **소프트 드롭**: 아래 방향키 (빠른 하강)
- **하드 드롭**: 스페이스바 (즉시 낙하)
- **일시정지**: ESC 키

---

## 게임 모드

### 1. 싱글 플레이 (Single Play)

기본 테트리스 게임으로, 혼자서 블록을 쌓으며 높은 점수를 목표로 합니다.

**주요 기능**
- 3가지 난이도 선택 (Easy, Normal, Hard)
- 일반 모드 / 아이템 모드 선택
- 다음 블록 미리보기
- 실시간 점수 표시
- 스코어보드 기록

### 2. 로컬 멀티플레이 (Local Multiplayer)

같은 컴퓨터에서 2명이 동시에 플레이하는 대전 모드입니다.

**주요 기능**
- 화면 분할 (좌/우)
- 독립적인 키보드 입력
  - Player 1: WASD + Space
  - Player 2: 방향키 + Enter
- 공격 라인 전송 (2줄 이상 클리어 시)
- 승패 판정 (상대방 게임오버 시 승리)

### 3. P2P 네트워크 멀티플레이 (Network Multiplayer)

인터넷을 통해 원격 플레이어와 1대1 대전을 진행합니다.

**주요 기능**
- 호스트/클라이언트 구조
- IP 주소 입력으로 연결
- 실시간 게임 상태 동기화
- 공격 라인 전송
- 네트워크 상태 표시 (Ping, 연결 상태)
- 연결 끊김 감지 및 처리

---

## 게임 기능

### 난이도 시스템

게임의 어려움을 조절할 수 있는 3단계 난이도를 제공합니다.

- **Easy (쉬움)**
  - I-블록 출현 확률 +20%
  - 블록 낙하 속도 -20%
  - 초보자에게 적합

- **Normal (보통)**
  - 기본 설정
  - 균형잡힌 난이도

- **Hard (어려움)**
  - I-블록 출현 확률 -20%
  - 블록 낙하 속도 +20%
  - 숙련자에게 적합

### 아이템 모드

10줄을 클리어할 때마다 랜덤 아이템이 등장하는 특수 모드입니다.

**아이템 종류**

1. **줄 삭제 (LineClear)**: "L" 표시, 해당 줄 즉시 삭제
2. **무게추 (Weight)**: 4칸 너비, 즉시 하강하여 하단 블록 제거
3. **점수 2배 (DoubleScore)**: "2X" 표시, 10초간 점수 2배
4. **시간 감속 (TimeSlow)**: "T" 표시, 15초간 낙하 속도 감소
5. **폭탄 (Bomb)**: "B" 표시, 3×3 영역 블록 파괴

### 설정 (Settings)

게임 환경을 사용자 취향에 맞게 조정할 수 있습니다.

- **화면 크기**: Small / Medium / Large (3단계)
- **키 바인딩**: 모든 키 커스터마이징 가능
- **색맹 모드**: 색각 이상자를 위한 심볼/무늬 표시
- **난이도 선택**: Easy / Normal / Hard
- **스코어보드 초기화**: 모든 기록 삭제
- **기본값 복원**: 모든 설정을 초기 상태로 복구

설정은 자동으로 저장되며, 게임 종료 후에도 유지됩니다.

### 스코어보드 (Scoreboard)

최고 점수를 기록하고 순위를 확인할 수 있습니다.

- **Top 10 표시**: 상위 10개 기록 표시
- **모드/난이도 구분**: 각 모드별 별도 리더보드
- **이름 저장**: Top 10 진입 시 이름 입력 가능
- **하이라이트**: 방금 저장한 기록 강조 표시
- **영구 저장**: 게임 종료 후에도 기록 유지

---

## 멀티플레이 기능

### 로컬 멀티플레이 (Local Multiplayer)

**연결 방법**
1. 메인 메뉴에서 "로컬 멀티" 선택
2. 난이도 및 모드 선택
3. 게임 시작

**게임 규칙**
- 각 플레이어는 독립적인 보드에서 플레이
- 2줄 이상 클리어 시 상대방에게 공격 라인 전송
- 공격 라인 전송량
  - 2줄: 1줄 전송
  - 3줄: 2줄 전송
  - 4줄: 4줄 전송
- 한쪽이 게임오버되면 상대방 승리

**화면 구성**
- 좌측: Player 1 보드, 다음 블록, 점수
- 우측: Player 2 보드, 다음 블록, 점수
- 중앙: 구분선

### P2P 네트워크 멀티플레이 (Network Multiplayer)

**서버 (호스트) 역할**
1. 메인 메뉴에서 "네트워크 멀티" → "서버" 선택
2. 자동으로 서버 시작 및 IP 주소 표시
3. 클라이언트 연결 대기
4. 연결 성공 시 게임 시작

**클라이언트 역할**
1. 메인 메뉴에서 "네트워크 멀티" → "클라이언트" 선택
2. 서버의 IP 주소 입력
3. 연결 시도
4. 연결 성공 시 게임 시작

**네트워크 기능**
- **실시간 동기화**: 양측 게임 상태 실시간 전송
- **공격 라인 전송**: 로컬 멀티와 동일한 규칙
- **Ping 표시**: 네트워크 지연 시간 실시간 표시
  - 초록색: < 100ms (양호)
  - 노란색: 100-200ms (주의)
  - 빨간색: > 200ms (지연)
- **연결 끊김 처리**: 5초간 응답 없으면 자동 종료
- **최근 IP 저장**: 최대 5개의 접속 이력 저장 (recentIPs.json)

### 네트워크 프로토콜 상세

P2P 멀티플레이는 TCP 소켓 기반의 커스텀 프로토콜을 사용합니다.

#### 메시지 타입 (MessageType)

| 메시지 타입 | 방향 | 설명 | 페이로드 |
|------------|------|------|----------|
| **PLAYER_INPUT** | 양방향 | 플레이어 입력 전송 | PlayerInput (이동/회전/드롭) |
| **ATTACK_LINES** | 양방향 | 공격 라인 전송 | AttackLine (줄 수, 패턴) |
| **GAME_START** | 서버→클라이언트 | 게임 시작 신호 | - |
| **GAME_END** | 양방향 | 게임 종료 및 승패 | winnerId, loserId |
| **DISCONNECT** | 양방향 | 연결 종료 요청 | - |
| **PING** | 클라이언트→서버 | 연결 상태 확인 | timestamp |
| **PONG** | 서버→클라이언트 | Ping 응답 | timestamp |
| **GAME_SNAPSHOT** | 양방향 | 게임 상태 동기화 | 보드 상태, 점수, 다음 블록 |
| **ITEM_DATA** | 양방향 | 아이템 정보 전송 | 아이템 종류, 위치 |

#### 연결 흐름

```
[서버]                          [클라이언트]
   │                                │
   │◄──────── TCP Connect ──────────│
   │                                │
   │────────── CONNECTED ───────────►│
   │                                │
   │◄────────── READY ──────────────│
   │                                │
   │──────── GAME_START ────────────►│
   │                                │
   │◄────── PLAYER_INPUT ───────────│
   │──────── PLAYER_INPUT ──────────►│
   │                                │
   │◄────── ATTACK_LINES ───────────│
   │──────── ATTACK_LINES ──────────►│
   │                                │
   │────────── GAME_END ────────────►│
   │                                │
   │──────── DISCONNECT ────────────►│
   └────────────────────────────────┘
```

#### 하트비트 메커니즘

- **Ping 주기**: 1초마다 클라이언트가 PING 메시지 전송
- **Pong 응답**: 서버가 즉시 PONG으로 응답
- **타임아웃**: 5초간 PONG 미수신 시 연결 끊김으로 판단
- **Ping 계산**: RTT (Round-Trip Time) = PONG 수신 시간 - PING 전송 시간

---

## 기술 스택

### 개발 환경

- **언어**: Java 1.8+
- **빌드 도구**: Gradle 9.1.0
- **UI 프레임워크**: Java Swing
- **네트워크**: Java Socket (TCP)
- **데이터 직렬화**: JSON (org.json 또는 Gson)
- **테스트**: JUnit 5
- **버전 관리**: Git

### 실행 환경

- **운영체제**: Windows 10 이상 또는 macOS 10.14 이상
- **최소 사양**: 
  - CPU: 1.2GHz 이상
  - RAM: 1GB 이상
  - 저장 공간: 500MB 이상
- **Java**: JRE 1.8 이상 필요

### 주요 라이브러리

- **Swing**: GUI 렌더링
- **java.net**: 네트워크 통신
- **java.util.prefs**: 설정/리더보드 저장
- **java.util.concurrent**: 멀티스레딩

---

## 빌드 및 실행

### 빌드 방법 (Windows PowerShell)

```powershell
# 클린 빌드
./gradlew.bat clean
./gradlew.bat build

# 테스트 실행
./gradlew.bat test

# 앱 실행
./gradlew.bat run
```

### 배포 파일 생성

```powershell
# 실행 가능한 JAR 파일 생성
./gradlew.bat jar

# 배포 패키지 생성 (실행 스크립트 포함)
./gradlew.bat installDist
```

### 실행 환경

- **운영체제**: Windows 10 이상 또는 macOS 10.14 이상
- **최소 사양**: CPU 1.2GHz, RAM 1GB, 여유 공간 500MB
- **Java**: JRE 1.8 이상 필요

---

## 테스트 및 품질

### 테스트 커버리지

- **목표**: 라인 커버리지 70% 이상
- **단위 테스트**: 핵심 로직 검증 (블록 생성, 점수 계산, 충돌 감지)
- **통합 테스트**: 멀티플레이 시나리오, 네트워크 통신
- **테스트 프레임워크**: JUnit 5

### 주요 테스트 항목

#### 1. 블록 생성 테스트
- **RWS 알고리즘 분포 검증**: 1,000회 이상 샘플링으로 ±5% 오차 허용
- **난이도별 가중치 확인**: Easy/Normal/Hard에서 I-블록 출현 비율

#### 2. 점수 시스템 테스트
- **하강 점수**: 블록 1칸당 +1점 검증
- **라인 클리어**: 1~4줄 동시 삭제 시 점수 계산
- **비활성 페널티**: 2초/5초 간격 -10점 감소 검증
- **하드 드롭**: 낙하 거리만큼 점수 증가

#### 3. 아이템 시스템 테스트
- **스폰 타이밍**: 10줄마다 아이템 생성 검증
- **아이템 효과**: 각 아이템(LineClear, Weight, DoubleScore, TimeSlow, Bomb) 동작 확인
- **아이템 지속 시간**: 시간 제한 아이템(DoubleScore, TimeSlow) 만료 확인

#### 4. 멀티플레이 테스트
- **공격 라인 계산**: 2줄→1줄, 3줄→2줄, 4줄→4줄 검증
- **승패 판정**: 게임오버 시 상대방 승리 처리
- **세션 관리**: 로컬/네트워크 세션 생성 및 정리

#### 5. 네트워크 테스트
- **메시지 송수신**: 모든 MessageType 전송/수신 검증
- **연결 끊김 처리**: 5초 타임아웃 검증
- **Ping/Pong**: RTT 계산 정확도

### 코드 품질 관리

- **책임 분리**: MVC 패턴, 계층별 역할 분리
- **예외 처리**: 네트워크 오류, 파일 I/O 오류 처리
- **로깅**: 게임 이벤트, 네트워크 상태 로깅
- **코드 리뷰**: Pull Request 기반 코드 리뷰

---

## 개발 프로세스

### 버전 관리

- **Git 브랜치 전략**:
  - `main`: 안정 버전
  - `develop`: 개발 진행 중인 브랜치
  - `feature/*`: 기능 개발 브랜치
  - `bugfix/*`: 버그 수정 브랜치
  - `test-multi`: 멀티플레이 테스트 브랜치

### 개발 단계

1. **요구사항 1**: 기본 테트리스 게임 구현
   - 싱글 플레이, 점수 시스템, 설정, 스코어보드
   
2. **요구사항 2**: 난이도 시스템 및 아이템 모드
   - 3단계 난이도, RWS 알고리즘, 5종 아이템
   
3. **요구사항 3**: 멀티플레이 구현
   - 로컬 멀티플레이, P2P 네트워크 멀티플레이

### 협업 도구

- **버전 관리**: GitHub
- **프로젝트 관리**: Notion
- **커뮤니케이션**: Discord, Notion 코멘트

---

## 참고 문헌

- **Roulette Wheel Selection**: 
  - [Wikipedia - Fitness Proportionate Selection](https://en.wikipedia.org/wiki/Fitness_proportionate_selection)
  - Lipowski, A., Lipowska, D.: Roulette-wheel selection via stochastic acceptance. Physica A, 2012
- **Java Swing Documentation**: [Oracle Java Swing Tutorial](https://docs.oracle.com/javase/tutorial/uiswing/)
- **Java Socket Programming**: [Oracle Networking Tutorial](https://docs.oracle.com/javase/tutorial/networking/)
