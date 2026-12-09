# 중첩할 수 없는 경우

[Git It iOS View 내부 선언 컨벤션(view-declarations.md)](../view-declarations.md)의 규칙 문서입니다.

Swift 제약으로 중첩이 불가능하거나 중첩이 호출부를 해치는 경우가 있습니다.

- 프로토콜은 타입에 중첩할 수 없습니다.
- 제네릭 타입에 중첩한 타입은 제네릭 인자마다 다른 타입이 되어 호출부가
  `ExampleShell<A, B>.Item`처럼 인자를 적어야 합니다.

해당하는 선언만 같은 파일의 최상위에 두고 이름에 소유 View를 남깁니다(`ExampleShell`의 `ExampleShellItem`).
이때도 나머지 규칙 — 변형 값의 소유 위치, 접근 수준 — 은 동일하게 지킵니다. 예외는
중첩할 수 없는 선언 하나에만 적용하며 같은 View의 다른 선언까지 최상위로 꺼내지
않습니다.

**제네릭 View의 `Constant`는 이 예외가 아닙니다.** `static` 저장 프로퍼티 제약은
§2.1에 따라 `static var` 연산 프로퍼티로 해소하므로 `Constant`는 제네릭 View에서도
중첩합니다.

