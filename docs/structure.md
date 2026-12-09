# 씬그래프 전체 구조: 노드와 엣지

씬그래프 JSON 하나는 시행 한 번이다. 이 문서는 세 예시(`p4_cutting_error`, `aria_261104_test0`, `aria_261203_unity`)에 실제로 쓰인 필드를 모아 노드와 엣지로 정리한다. 필드 이름이 예시마다 다른 곳은 [정규 이름](#정규-이름과-기존-예시의-대응)을 정했다.

## 한눈에 보기

```mermaid
flowchart LR
    subgraph SP["공간 (objects, relations)"]
        PK["Object<br/>realm=physical<br/>실물 키·LCD"]
        LB["Object<br/>realm=logical<br/>버튼 기능·영역"]
        UO["Object<br/>realm=unity<br/>유니티 버튼·토치"]
        PK -->|actuates| LB
        LB -->|represented_by| UO
        PK -->|"part_of · controls"| PK
        UO -->|"part_of · acts_on"| UO
    end
    subgraph TM["시간 (humans, states, events, observations, interpretations)"]
        H["Human"]
        ST["State<br/>구간"]
        EV["Event<br/>시점"]
        OB["Observation<br/>관찰 발언"]
        IN["Interpretation<br/>판단·의도·계획 발언"]
    end
    subgraph DC["판단 (decision_graph)"]
        DP["DecisionPoint<br/>DP1~DP5"]
        DR["DecisionRecord<br/>UPDATE 기록"]
        DP -->|NEXT| DP
        DP -->|"UPDATE (records)"| DR
    end
    EV -->|actor_id| H
    EV -->|target_id| LB
    EV -->|physical_key_id| PK
    EV -->|effects| ST
    ST -->|object_id| UO
    OB -->|related_event_id| EV
    IN -->|selected_action_id| EV
    IN -->|observation_ids| OB
    DR -.->|evidence_refs| EV
    DR -.->|evidence_refs| ST
    DR -.->|evidence_refs| OB
    DR -.->|evidence_refs| IN
```

엣지는 세 계열이다.

| 계열 | 저장 위치 | 연결하는 노드 | 예 |
|---|---|---|---|
| **공간 관계** | `relations[]` | Object ↔ Object | 파란 키 `actuates` 점화 버튼 |
| **참조** | 각 노드의 `*_id` 필드 | 시간 노드 → 공간·시간 노드 | 버튼 누름의 `target_id` = 점화 버튼 |
| **판단** | `decision_graph.edges[]` | DP ↔ DP, 기록 → 근거 | DP3 `NEXT` DP4, 기록의 `evidence_refs` |

## 노드

모든 노드는 `id`를 가진다. 시각은 시행 시작을 0으로 하는 ms이고, 구간은 `[start_ms, end_ms)`다. `null`은 측정되지 않았다는 뜻이며 기본값으로 해석하지 않는다.

### Object: `objects[]`

| 속성 | 필수 | 값 | 설명 |
|---|---|---|---|
| `id` | O | 문자열 | 실물 `PHYS_*`, 버튼 `BTN_*`, 유니티 `U_*`, 영역 `*_ZONE` |
| `type` | O | 아래 표 | 객체 종류 |
| `name` | O | 문자열 | 사람이 읽는 이름 |
| `realm` | O | `physical` / `logical` / `unity` | 객체가 속한 층 |
| `Affordance` | | `{action, effects[]}` | 가능한 조작과 기대 효과. `effects[]`는 `{object_id, attribute, value, status}` |
| `Geometry` | | `{frame_id, unit, pose, bounds, source}` | 3D 위치. 없으면 `null` |
| `unity_path` | | 문자열 | 유니티 씬 계층 경로 (unity만) |
| `lcd_text` | | 문자열 | 눌렀을 때 LCD에 뜨는 글자 (실물 키만) |
| `note` | | 문자열 | 보충 설명 |

| realm | 의미 | type | 261203 개수 |
|---|---|---|---|
| `physical` | 손에 닿는 실물 | `control_panel`, `screen`, `physical_key_group`, `physical_key` | 11 |
| `logical` | 위치 없는 기능과 구역 | `button`, `region` | 15 |
| `unity` | 유니티 씬의 3D 객체 | `virtual_scene`, `gantry`, `control_station`, `control_panel`, `virtual_button`, `torch`, `workpiece`, `screen`, `signal_tower`, `text_panel` | 21 |

`Geometry`는 유니티 객체 20개에만 있다 (`UNITY_WORLD`, m, 정지 자세의 경계 상자). 실물 제어판은 실측 좌표가 없다.

### Human: `humans[]`

| 속성 | 필수 | 값 |
|---|---|---|
| `id` | O | `HUMAN_1` |
| `type` | O | `Human` |
| `role` | | `expert` 등, 모르면 `null` |
| `role_status` | | 모를 때 `UNKNOWN` |

작업자는 `objects`에 넣지 않는다.

### State: `states[]`

일정 시간 이어지는 값이다.

| 속성 | 필수 | 값 | 설명 |
|---|---|---|---|
| `object_id` | O | Object id | 상태를 가진 객체 |
| `attribute` | O | 문자열 | `display_text`, `process_state`, `flame` 등 |
| `value` | O | 문자열·불리언 | 그 구간의 값 |
| `start_ms` / `end_ms` | O | ms | 구간. 끝이 기록되지 않았으면 `end_ms=null` |
| `source` | O | 문자열 | 판독 출처 |
| `task_state` | | `S0`~`S4` | 레포 기준 작업 상태 |
| `label` | | 문자열 | 상태 이름 (예: `점화`) |
| `confirmed_at_ms` | | ms | 상태가 확인된 시각. 변화 시작(`start_ms`)과 다를 때 |
| `start_basis` | | 문자열 | `start_ms`를 정한 근거 |
| `flags` | | `{이름: bool}` | 유니티 공정 상태의 세부 플래그 (가스 개방, 불꽃 등) |
| `frame` | | 정수 | 판독한 영상 프레임 |

`UNITY_SCENE.process_state`의 값은 유니티 번호(`S0`~`S6`, `E1`)이고 `task_state`는 레포 번호(`S0`~`S4`)다. 두 번호는 다르다.

### Event: `events[]`

특정 시각의 사건이다. 종류별로 쓰는 속성이 다르다.

| type | 의미 | 주요 속성 |
|---|---|---|
| `button_press` | 버튼 누름 | `actor_id`, `target_id`(논리 버튼), `physical_key_id`, `effects`, `stated_intent_id`, `target_status`, `time_precision_ms` |
| `key_contact` | 키를 짚었지만 화면 변화 없음 | `actor_id`, `target_id`, `end_ms` |
| `gaze_fixation` | 객체를 바라봄 | `actor_id`, `target_id`, `end_ms` |
| `look_at_machine` | 머리를 들어 절단기 쪽을 봄 (시선 데이터가 없을 때) | `actor_id`, `target_id`, `end_ms` |
| `unity_auto_transition` | 버튼 없이 유니티가 다음 상태로 넘어감 | `target_id`, `transition` |
| `system_interruption` | 녹화·시뮬레이션 중단 (팝업 등) | `target_id`, `description` |
| `error_sound` | 오류음 자극 | `signal` |

공통 속성은 `id`, `type`, `time_ms`, `source`이고 선택 속성으로 `end_ms`, `frame`, `description`이 있다.

`button_press.effects`는 누름의 결과를 실물과 유니티로 나눠 적는다.

```json
"effects": {
  "physical": {"object_id": "SCREEN_1", "value": "IGNITING", "time_ms": 92892},
  "unity":    {"object_id": "UNITY_SCENE", "value": "S3", "status": "OBSERVED", "time_ms": 93092}
}
```

유니티가 반응하지 않았으면 `unity.status = NO_CHANGE_OBSERVED`, `value = null`이고 기대값은 `expected`에 둔다.

### Observation: `observations[]`

작업자가 말한 관찰이다.

| 속성 | 필수 | 값 | 설명 |
|---|---|---|---|
| `actor_id` | O | Human id | 말한 사람 |
| `start_ms` / `end_ms` | O | ms | 발언 구간 |
| `text` | O | 문자열 | 발언 (교정본) |
| `source` | O | 문자열 | `mic.wav`, `participant_report` 등 |
| `related_event_id` | | Event id | 관찰의 대상이 된 사건 |
| `cue` | | 문자열 | 관찰 단서 (`flame_stability` 등) |
| `text_status` | | `ASR_CONFIRMED` / `SCRIPT_MATCH_LOW_CONFIDENCE` | 받아쓰기 신뢰도 |
| `transcript` | | 문자열 | 받아쓰기 원문 |

### Interpretation: `interpretations[]`

작업자가 말한 판단, 의도, 계획이다. Observation의 속성에 다음이 더해진다.

| 속성 | 값 | 설명 |
|---|---|---|
| `kind` | `judgment` / `intention` / `plan` | 판단, "누르겠습니다", "~하면 차단합니다" |
| `stated_button_id` | Object id | 말한 버튼 |
| `selected_action_id` | Event id | 실제로 이어진 누름 (사후에만 알 수 있음) |
| `observation_ids` | Observation id 목록 | 판단의 근거로 말한 관찰 |
| `withheld_action_ids` / `planned_action_ids` | Object id 목록 | 보류한 조작, 조건부로 계획한 조작 |
| `trigger` / `monitor_cues` | 문자열 | 계획의 조건, 감시할 단서 |
| `severity` / `severity_status` | `HIGH` 등 / `NOT_REPORTED` | 작업자가 직접 말한 위험도 |
| `reason` | 문자열 | 작업자가 말한 이유 |

### DecisionPoint: `decision_graph.nodes[]`

| 속성 | 값 | 설명 |
|---|---|---|
| `id` / `label` | `DP1`~`DP5` / 이름 | 판단 지점 |
| `type` | `DecisionPoint` | |
| `required_state` / `target_state` | `S0`~`S4` | 시작 상태와 목표 상태 |
| `latest_event_id` | DecisionRecord id | 이 DP의 최신 기록. 없으면 `null` |
| `observed_window` | `{start_ms, end_ms, ...}` | 실제 녹화에서 이 DP에 해당한 구간과 요약 (시선 비율 등) |

### DecisionRecord: `UPDATE.records[]`

| 속성 | 값 | 설명 |
|---|---|---|
| `id` / `time_ms` | | 기록 ID와 시각 |
| `previous_event_id` | DecisionRecord id | 바로 앞 기록 (사건 ID가 아님) |
| `task_state` / `unity_state` | `S0`~`S4` / `S0`~`S6` | 그 시각의 작업 상태와 유니티 상태 |
| `observation.evidence_refs` | JSON Pointer 목록 | 근거 노드 (`/events/23` 등) |
| `inference.user_state` / `status` | `Normal Execution`, `UNKNOWN` 등 / `RULE_MATCHED`, `INSUFFICIENT_EVIDENCE` | 규칙 판정 |
| `inference.primary_rule` / `matched_rules` / `rule_checks` | `R1` 등 | 대표 규칙, 일치 규칙, 조건별 결과 |
| `inference.expert_severity` / `belief` | | 기준 위험도, 작업자가 판단했을 위험도 |

## 엣지

### 공간 관계: `relations[]`

| 속성 | 필수 | 값 |
|---|---|---|
| `id` | O | `relation_NN` |
| `source` / `target` | O | Object id |
| `type` | O | 아래 표 |
| `layer` | O | `Semantic` (소속) / `Functional` (기능) |
| `status` | | `OBSERVED` / `ASSUMED` / `FROM_BUTTON_MAP`. 생략하면 정의상 관계 |
| `note` | | 보충 설명 |

| type | layer | source → target | 의미 | 261203 개수 |
|---|---|---|---|---|
| `part_of` | Semantic | 부분 → 전체 | 소속 (버튼 → 영역 → 제어판) | 45 |
| `controls` | Functional | 조작부 → 표시·씬 | 눌러서 바꿈 (키 → LCD, 버튼 → 유니티 씬) | 18 |
| `represented_by` | Functional | logical → unity | 버튼 기능을 유니티에서 나타내는 객체 | 11 |
| `actuates` | Functional | physical → logical | 실물 키가 버튼 기능을 작동시킴 | 7 |
| `acts_on` | Functional | unity → unity | 도구가 대상에 작용 (토치 → 강판) | 1 |
| `digital_counterpart_of` | Functional | unity → physical | 유니티 씬이 실물 장비의 디지털 대응물 | 1 |

`FROM_BUTTON_MAP`은 유니티 빌드에 들어 있던 버튼 대응표(확정 전 제안본)에서 온 관계다.

### 참조: 노드의 `*_id` 필드

| 필드 | 출발 노드 | 도착 노드 | 의미 |
|---|---|---|---|
| `actor_id` | Event, Observation, Interpretation | Human | 누가 |
| `target_id` | Event | Object | 무엇에 (누른 버튼, 바라본 객체) |
| `physical_key_id` | Event | Object (physical) | 실제로 누른 키 |
| `effects.*.object_id` | Event | Object | 결과가 나타난 객체 |
| `object_id` | State | Object | 상태를 가진 객체 |
| `stated_intent_id` | Event | Interpretation | 누름 직전에 말한 의도 |
| `related_event_id` | Observation | Event | 관찰한 사건 |
| `selected_action_id` | Interpretation | Event | 판단 뒤 실제 조작 |
| `observation_ids` | Interpretation | Observation | 판단의 근거 관찰 |
| `stated_button_id`, `withheld_action_ids`, `planned_action_ids` | Interpretation | Object | 말한·보류한·계획한 버튼 |
| `Affordance.effects[].object_id` | Object | Object | 누르면 바뀔 것으로 기대되는 객체 |

### 판단: `decision_graph.edges[]`

| type | source → target | 속성 | 의미 |
|---|---|---|---|
| `NEXT` | DP*n* → DP*n+1* | `id` | 절차 순서. 실제 수행 완료를 뜻하지 않는다 |
| `UPDATE` | 이전 기록의 DP → 현재 기록의 DP | `id`, `records[]` | 같은 DP 안의 갱신은 self-loop, DP가 바뀌면 다음 DP로 |
| `evidence_refs` | DecisionRecord → 시간 노드 | JSON Pointer | 기록의 근거 |

## 정규 이름과 기존 예시의 대응

새 데이터는 왼쪽 이름을 쓴다. 기존 예시 파일은 바꾸지 않았다.

| 정규 이름 | 기존 이름 (예시) | 비고 |
|---|---|---|
| `interpretations[]` | `interpretation` (p4) | 단일 기록 → 배열. p4는 `interpretations`가 없다 |
| `events[].effects.physical` | `events[].observed_effect` 문자열 (261104) | 객체·값·시각을 나눠 적는다 |
| `events[].physical_key_id` → physical Object | `events[].physical_key`, `key_group` (261104) | 키를 객체로 둔다 |
| `events[].stated_intent_id` | `events[].target_evidence` (261104) | 의도 발언 → 누름 연결 |
| `BTN_IGNITION` | `BTN_IGNITE` (261104) | 소속도 작업 제어 영역 → 가스 제어 영역 |
| `objects[].realm` | 없음 (p4, 261104) | 없으면 실물 제어판 기준 (physical/logical 혼합) |
| `Geometry.bounds {min, max}` | `Geometry.min`, `max` (261203), `Geometry.bounds` (p4) | 위치는 `pose`, 크기는 `bounds` |
| `observations[].text` | `observations[].description` (p4) | |
| `observed_window.gaze_usable_ratio` | `gaze_valid_ratio` (261104) | 261104는 유효 샘플 비율, 261203은 객체에 닿은 비율로 정의가 다르다 |

## 한계

- 공간 관계는 의미·기능 관계뿐이다. "위에 있다", "가깝다" 같은 기하 관계는 없다.
- 유니티 위치는 정지 자세의 값이라 토치 이동은 담기지 않는다. 작업자의 위치도 없다.
- `selected_action_id`처럼 미래 사건을 가리키는 필드는 사후 추출에서만 채울 수 있다.
