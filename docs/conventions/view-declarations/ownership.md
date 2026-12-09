# 선언 소유 판단

[Git It iOS View 내부 선언 컨벤션(view-declarations.md)](../view-declarations.md)의 규칙 문서입니다.

**View가 소유하는 선언은 예외 없이 `private`입니다.** 접근 수준을 넓혀야 컴파일되는
상황은 규칙의 예외가 아니라 **그 선언의 소유자를 잘못 정했다는 신호**입니다. 접근
제어자를 푸는 대신 소유를 다시 정합니다.

| 증상 | 실제 문제 | 해결 |
| --- | --- | --- |
| 서브뷰 파일이 부모 View의 `Constant`를 참조한다 | 상수의 소유자가 부모가 아니다 | 서브뷰가 자기 `Constant`를 갖거나, 같은 값이 필요하면 생성자로 주입받습니다(§2.1) |
| 여러 View가 같은 값을 참조한다 | 그 값은 한 View의 상수가 아니다 | [View 토큰 컨벤션 — 레이아웃·모서리·컨트롤 크기(layout-metrics.md)](../view-tokens/layout-metrics.md)에 따라 DesignSystem 토큰으로 승격합니다 |
| 화면과 서브뷰가 같은 표시 모델을 주고받는다 | 표시 모델은 View 소유 선언이 아니다 | View에 중첩하지 않고 최상위 타입으로 분리해 [파일·형태 어휘 컨벤션 — 파일 규칙(one-type-per-file.md)](../file-vocabulary/one-type-per-file.md)에 따라 자기 파일에 둡니다 |

표시 모델을 View에 중첩하면 그 View의 내부 선언인 것처럼 보이지만, 실제로는 화면과
서브뷰가 주고받는 **경계 타입**입니다. 경계 타입은 중첩 대상이 아닙니다.

UIComponent가 초기화 인자로 받는 `DisplayModel`은 이 표의 대상이 아닙니다. 컴포넌트 한 곳의
공개 초기화 계약이므로 `public`으로 컴포넌트에 중첩합니다([View 내부 선언 — 내부 선언(internal-declarations.md)](./internal-declarations.md)).

**예외는 화면이 서브뷰에게 제공하는 `typealias` 하나뿐입니다.** 서브뷰가 TCA·Domain에
의존하지 않도록 화면이 이름만 다시 붙이는 선언이므로, 서브뷰 파일에서 참조되는 것이 이
선언의 목적 자체입니다([View 컨벤션 — 화면 전용 서브뷰(screen-subview.md)](../view/screen-subview.md)). 이름이 아니라
값을 담는 표시 타입은 위 표 세 번째 행대로 최상위 타입으로 분리합니다.
