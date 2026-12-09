# 분리 절차

[Git It iOS UIComponent 컨벤션(ui-component.md)](../ui-component.md)의 규칙 문서입니다.

1. 화면과 사용처에서 독립적으로 이름 붙일 수 있는 표현 책임을 찾습니다.
2. 후보들의 외형이 아니라 입력 필드, 상태와 경계값을 비교합니다.
3. 의미가 모두 일치할 때만 하나의 초기화 인자·`Binding`·콜백 계약을 정의합니다.
4. Feature의 State, Action 또는 업무 모델 없이 계약을 정의합니다.
5. 정의한 공개 계약에 §3.2의 판정 질문을 순서대로 적용해 역할 폴더를 정합니다.
6. 보조 타입은 컴포넌트 내부에 중첩합니다. 표시 값이 2개 이상이면 `DisplayModel`로 묶고 기본값이
   있는 상태는 상태 선언 메서드로 둡니다([표시 값, Binding과 콜백(display-value-binding-callback.md)](../view/display-value-binding-callback.md)).
7. 분리 전후의 표시 상태, 사용자 입력 전달과 접근성 의미가 보존되는지 검증합니다.
