# XRMemory Scene Graph

제어판의 공간 구성과 작업자의 관찰·판단·조작 기록을 연결하는 데이터 구조

## 전체 구조

씬그래프 JSON 하나는 시행 한 번이다. 노드는 공간·시간·판단의 세 부분에 속하고, 엣지는 공간 관계(`relations`), 노드 간 참조(`*_id`), 판단 엣지(`NEXT`·`UPDATE`) 세 계열이다. 노드와 엣지의 속성 전체는 [docs/structure.md](docs/structure.md)에 있다.

```mermaid
flowchart LR
    subgraph SP["공간"]
        PK["Object · physical<br/>실물 키·LCD"] -->|actuates| LB["Object · logical<br/>버튼 기능·영역"]
        LB -->|represented_by| UO["Object · unity<br/>유니티 버튼·토치"]
    end
    subgraph TM["시간"]
        H["Human"]
        ST["State (구간)"]
        EV["Event (시점)"]
        OB["Observation"]
        IN["Interpretation"]
    end
    subgraph DC["판단"]
        DP["DecisionPoint DP1~DP5"] -->|NEXT| DP
        DP -->|UPDATE| DR["DecisionRecord"]
    end
    EV -->|actor_id| H
    EV -->|target_id| LB
    EV -->|effects| ST
    ST -->|object_id| UO
    OB -->|related_event_id| EV
    IN -->|selected_action_id| EV
    DR -.->|evidence_refs| EV & ST & OB & IN
```

| 노드 | 저장 위치 | 핵심 속성 |
|---|---|---|
| Object | `objects[]` | `id`, `type`, `name`, `realm`, `Affordance`, `Geometry` |
| Human | `humans[]` | `id`, `type`, `role` |
| State | `states[]` | `object_id`, `attribute`, `value`, `start_ms`, `end_ms`, `task_state` |
| Event | `events[]` | `type`, `time_ms`, `actor_id`, `target_id`, `effects` |
| Observation | `observations[]` | `actor_id`, `start_ms`, `end_ms`, `text`, `related_event_id` |
| Interpretation | `interpretations[]` | `kind`, `text`, `stated_button_id`, `selected_action_id`, `severity` |
| DecisionPoint | `decision_graph.nodes[]` | `id`, `required_state`, `target_state`, `latest_event_id` |
| DecisionRecord | `decision_graph.edges[].records[]` | `time_ms`, `task_state`, `evidence_refs`, `inference` |

| 공간 관계 | layer | 의미 |
|---|---|---|
| `part_of` | Semantic | 소속 (버튼 → 영역 → 제어판) |
| `controls` | Functional | 눌러서 바꿈 (키 → LCD, 버튼 → 유니티 씬) |
| `actuates` | Functional | 실물 키 → 버튼 기능 |
| `represented_by` | Functional | 버튼 기능 → 유니티 객체 |
| `acts_on` | Functional | 도구 → 대상 (토치 → 강판) |
| `digital_counterpart_of` | Functional | 유니티 씬 → 실물 장비 |

## 합성 예시의 구조 (p4_cutting_error)

```mermaid
flowchart TD
    J["p4_cutting_error.json"]
    J --> A["기본 정보"]
    A --> A1["scene_id · trial_id · scenario"]
    A --> A2["metadata: 시간 기준·좌표계"]
    J --> B["공간 구성"]
    B --> B1["objects: 제어판·화면·영역·버튼"]
    B --> B2["relations: 포함·기능 관계"]
    J --> C["전문가 절차"]
    C --> C1["humans: 작업자"]
    C --> C2["events · states: 사건·화면 상태"]
    C --> C3["observations · interpretation: 관찰·판단"]
    J --> D["decision_graph"]
    D --> D1["nodes: 판단 지점 DP1~DP5"]
    D --> D2["edges: NEXT · UPDATE"]
    D2 --> D3["UPDATE.records: 시간순 갱신 기록"]
```

### 공간과 행동 연결

절단산소 차단 버튼에 관련된 객체와 기록만 표시했다. 실선의 이름은 관계 유형 또는 참조 필드다.

```mermaid
flowchart TD
    BTN["절단산소 차단 버튼"] -->|part_of| Z["가스 제어 영역"]
    Z -->|part_of| M["제어판"]
    S["화면 SCREEN_1"] -->|part_of| M
    BTN -->|controls| S
    E["event_02: 버튼 누름"] -->|target_id| BTN
    E -->|actor_id| H["HUMAN_1: 숙련자"]
    ST["states: 공급 표시 true → false"] -->|object_id| S
```

### Decision 기록 연결

NEXT는 DP1~DP5의 절차 순서다. UPDATE는 판단 지점의 갱신 기록이며, 이 예시에서는 DP5 → DP5 에지 하나에 네 기록을 쌓는다. 점선은 기존 JSON 기록에 대한 참조다.

```mermaid
flowchart TD
    DP["DP5: 절단 중 이상 대응"] -->|"UPDATE: DP5 → DP5"| U["records"]
    U --> R1["10초: 오류음"]
    U --> R2["12.1초: 판단 보고"]
    U --> R3["12.4초: 버튼 누름"]
    U --> R4["12.43초: 화면 변화"]
    R1 -.->|참조| E1["events: event_01"]
    R2 -.->|참조| I["events: event_01 · observations · interpretation"]
    R3 -.->|참조| E2["events: event_02"]
    R4 -.->|참조| S["states: false 기록"]
```

| UPDATE 기록의 필드 | 내용 |
|---|---|
| `time_ms`, `previous_event_id` | 기록 시각과 이전 UPDATE 기록 ID |
| `observation.evidence_refs` | 사건·관찰·판단·상태 기록의 참조 |
| `inference` | 기준 위험도, 사용자 상태 추정, Belief |

12.1초의 HIGH 직접 보고를 Belief에 반영했다. 기준 위험도와 사용자 상태 추정은 근거 부족으로 UNKNOWN이다. DP1~DP4는 절차 정의만 있고 UPDATE 기록은 DP5에만 있다.

## 실제 녹화 예시: Aria 261104_test0

Project Aria 안경으로 녹화한 정상 절차 시행(9분 25초)에서 같은 구조로 추출한 씬그래프다. 영상·손 추적·머리 방향·구술(think-aloud)을 근거로 DP1~DP5 전체에 UPDATE 기록 56건이 쌓인다.

```mermaid
flowchart LR
    V["camera-rgb.mp4"] -->|LCD 판독| ST["states"]
    V -->|손가락 접촉 프레임| EV["events: button_press"]
    HT["handtracking.csv"] -->|접근 구간| EV
    VIO["vio_high_frequency.csv"] -->|머리 앙각| LK["events: look_at_machine"]
    MIC["mic.wav"] -->|받아쓰기·분류| OB["observations"]
    MIC --> IN["interpretations: 판단·의도·계획"]
    IN -->|의도 발언 → 버튼| EV
    ST & EV & LK & OB & IN --> DG["decision_graph UPDATE"]
```

| 파일 | 내용 |
|---|---|
| `examples/aria_261104_test0/scenegraph.json` | 추출된 씬그래프 |
| `examples/aria_261104_test0/annotation.json` | 수작업 주석 (화면 전환 프레임, 교정·분류한 발언) |
| `examples/aria_261104_test0/mic_script.md` | 구술 대본 |
| `tools/aria/` | 생성·받아쓰기 스크립트 |
| `viewer/index.html` | 추출 과정 시각화 (`python3 -m http.server` 후 `/viewer/`) |
| `docs/aria-extraction.md` | 추출 방법, 스키마 확장, 가정 |

## 실제 녹화 예시: Aria 261203 (유니티 포함)

실물 제어판과 유니티 절단기를 함께 쓴 정상 절차 3회(2026-12-03)의 씬그래프다. 실물 키 → 논리 버튼 → 유니티 버튼을 관계로 잇고, 누름의 결과를 제어판과 유니티로 나눠 기록한다.

| 파일 (`examples/aria_261203_unity/`) | 길이 | states | events | 구술 | UPDATE |
|---|---|---|---|---|---|
| `trial1.scenegraph.json` | 5:18 | 22 | 100 | 22 | 142 |
| `trial2.scenegraph.json` | 4:40 | 20 | 77 | 15 | 110 |
| `trial3.scenegraph.json` | 2:16 | 23 | 37 | 0 | 58 |

스키마 확장과 한계는 각 파일의 `metadata.schema_extensions`, `metadata.limits`에 있다. 유니티 상태는 실행 로그가 아닌 영상 판독값이고 버튼 대응표는 확정 전이다. Claude가 사후 추출했으며 사람의 검수 전이다.
