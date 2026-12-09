# Feature 분류 — 기능·화면 합성·전환 계층

[Git It iOS TCA 컨벤션 — Feature 분리(feature.md)](../feature.md)의 규칙 문서입니다.

**Feature 패키지의 모든 Reducer는 기능 Feature, 화면 합성 Feature, 전환 계층 중 정확히
하나로 분류합니다.** 분류는 이름이 아니라 State·Action·`body`의 실제 내용으로 판정하고,
코드에는 분류 표식을 붙이지 않습니다. 분류는 이 문서의 기준과 디렉터리 위치로 드러납니다.

## 세 분류

Reducer는 자식 합성 여부와 소유하는 상태의 성격으로 나눕니다. 기능 Feature는 관심사를,
화면 합성 Feature는 화면의 표시 범위를, 전환 계층은 전환 컨텍스트를 소유합니다.

### 분류 기준

| 분류 | 판정 조건 | 소유할 수 있는 것 | 소유하지 않는 것 |
| --- | --- | --- | --- |
| **기능 Feature** | 자식 Feature를 합성하지 않거나 기능 Feature만 합성하고, State가 [관심사 하나(definition-unit.md)](./definition-unit.md#관심사-판별)에 속한다 | 그 관심사의 상태 유형, 전이 규칙, Effect, delegate | View, 합성한 화면이나 상위를 식별하는 분기, 화면 전환 목적지 |
| **화면 합성 Feature** | Screen 하나에 대응하고 기능 Feature를 하나 이상 자식으로 합성한다 | 표시 범위(표시 전용 플래그, alert 표시 여부), 자식 결과에 대한 화면 고유 후속 동작, 상위로 올리는 delegate | 기능 관심사의 상태 유형, 자식 내부 상태의 직접 변경 |
| **전환 계층** | [TCA Navigation과 화면 연결 컨벤션의 Router-Feature와 화면 전환 소유(router.md)](../navigation/router.md) 또는 Shell로서 전환 컨텍스트 하나를 소유한다 | 활성 화면 값, 이동 이벤트, 자식 State의 보유·생성, 자식 delegate 해석 | 기능 관심사의 상태 유형, 자식 내부 필드의 직접 변경 |

### 판정 규칙

1. **관심사 하나만 가진 화면의 Feature는 기능 Feature입니다.** 화면이 그 Feature의 store를
   직접 관찰합니다. 감싸기만 하는 화면 합성 Feature를 새로 만들지 않습니다.
2. **자식을 합성하는 순간 그 Feature는 화면 합성 Feature나 전환 계층입니다.** 이때 자기
   화면만 쓰는 관심사를 함께 들고 있으면 그 관심사를 같은 화면 폴더의 기능 Feature로
   분리합니다.
3. **화면 고유 후속 동작은 관심사가 아닙니다.** 자식의 결과를 받아 실행하는 한 번의 후속
   Effect는 화면 합성 Feature에 남습니다.
4. **같은 관심사의 판정 근거는 상태 모델과 전이 규칙의 동일성입니다.** 이름·화면의
   유사성이나 "적재·실패·재시도" 같은 구현 패턴의 유사성은 근거가 아닙니다. 전이 규칙의
   차이가 재시도 조건이나 실패 표시 범위 같은 정책 차이이면 정본을 골라 하나로 통합하고
   차이를 기록합니다. 상태 모델이나 호출하는 Use Case가 다르면 같은 관심사로 보지 않습니다.
5. **통합 비용이 중복 유지 비용보다 크면 통합하지 않고 사유를 남깁니다.**
6. **상위는 자식 내부 필드를 직접 쓰지 않습니다.** 자식에 값을 알릴 때는 자식의 `input`을
   보냅니다. 자식 State의 생성과 초기화(`State()`로 다시 만들기, optional·`@Presents` 자식의
   생성)는 필드 변경이 아니라 수명 관리이므로 허용합니다.
7. **기능 Feature는 상위가 받은 의존성을 그대로 받습니다.** 상위는 자식을 위해 받은
   의존성을 구현 교체나 새 생성 없이 전달합니다.

## 공용 경계의 배치

기능 Feature는 사용 범위가 좁은 곳에 둡니다. 참조 방향은 **전환 계층 → 화면 → 공용**의
단방향이며, `Feature/Shared/**`는 흐름 디렉터리의 타입을 참조하지 않습니다.

### 배치 기준

| 사용 범위 | 배치 |
| --- | --- |
| 한 화면만 합성 | 그 화면 폴더 루트 |
| 한 전환 계층만 합성 | 그 흐름의 `Router/` |
| 같은 흐름의 둘 이상 화면 | `Feature/<흐름>/Shared/Reducers/` |
| 둘 이상 흐름 | `Feature/Shared/Reducers/` |
| 둘 이상 흐름이 쓰는 값 타입 | `Feature/Shared/Models/` |

- `Shared/Reducers/`에는 View를 두지 않습니다. 기능 상태를 그리는 View는 그 Feature를 합성한
  화면 폴더에 남습니다.
- 파일이 둘 이상인 기능 Feature는 타입 패밀리 폴더를 만듭니다
  (`Shared/Reducers/<Feature>/`).
- 테스트는 같은 축으로 둡니다(`Tests/Shared/Reducers/<Feature>Tests.swift`).
- 폴더 어휘는 [형태 어휘 표(shape-vocabulary.md)](../../file-vocabulary/shape-vocabulary.md)와
  [Feature 레이아웃(feature-layout.md)](../../directory-file/feature-layout.md)을 따릅니다.
- 같은 부모 아래 여러 번 합성되는 기능 Feature는 State에 인스턴스 식별자를 두고 취소 ID를
  인스턴스별로 만듭니다. `Scope`는 취소 ID의 범위를 나누지 않으므로, 식별자가 없으면 한
  인스턴스의 Effect가 다른 인스턴스의 Effect를 취소합니다. 식별자는 State 동등성 비교에서
  제외합니다.
