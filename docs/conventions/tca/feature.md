# Git It iOS TCA 컨벤션 — Feature 분리

**상태**: 초안

**작성일**: 2026-08-31

**최종 수정일**: 2026-09-21 (기능·화면 합성·전환 계층 세 분류와 판정 기준 추가)

## 목적

이 문서는 TCA(The Composable Architecture) Feature를 어떤 단위로 정의하고, 나눈
Feature를 어떻게 조합하며, Feature가 공개하는 표면을 어디까지로 제한할지를 정의합니다.
`State`·`Action` 설계는 [State 컨벤션(state.md)](./state.md)·[Action 컨벤션(action.md)](./action.md),
Reducer·Effect 작성은 [Effect 컨벤션(effect.md)](./effect.md), Navigation 출력은
[Navigation 컨벤션(navigation.md)](./navigation.md)이 소유합니다.

문서 우선순위, 문서 구조와 문서 간 참조 규칙은
[컨벤션 공통 원칙(README.md)](../common/README.md)이 소유합니다.

## 1. 적용 범위

- `sources/Projects/Feature/**`의 Feature 정의 단위 판단과 Feature 조합에 적용합니다.
- Feature가 App 또는 부모 Feature에 공개하는 표면(Reducer, 화면, delegate)에
  적용합니다.
- `State`·`Action` 설계, Reducer·Effect 작성과 Navigation 출력은 각 소유 문서가 적용
  범위를 갖습니다.

## 2. 정의 단위 — 관심사

Feature 하나의 정의 단위는 하나의 관심사입니다.

→ [정의 단위 — 관심사(definition-unit.md)](./feature/definition-unit.md)

Feature 패키지의 모든 Reducer는 관심사를 소유하는 기능 Feature, 기능 Feature를 합성해 화면
하나의 표시 범위를 소유하는 화면 합성 Feature, 전환 컨텍스트를 소유하는 전환 계층 중 정확히
하나로 분류합니다. 분류는 이름이 아니라 State·Action·`body`의 실제 내용으로 판정하며, 같은
관심사인지는 상태 모델과 전이 규칙의 동일성으로 판정합니다.

### 2.1 Feature 분류

→ [Feature 분류 — 기능·화면 합성·전환 계층(classification.md)](./feature/classification.md)

### 2.2 화면 전환 목적지

Router가 전환 단위로 삼는 목적지는 그 상태를 소유하는 Feature 또는 Feature 조합을 가져야 합니다.

→ [화면 전환 목적지(transition-destination.md)](./feature/transition-destination.md)

## 3. Feature 조합

관심사로 나눈 Feature는 상위 Feature가 조합합니다.

→ [Feature 조합(composition.md)](./feature/composition.md)

## 4. 정의 단위의 검증 — 단위 테스트

§2가 관심사 판단이라면 이 절은 그 판단의 검증입니다.

→ [정의 단위의 검증 — 단위 테스트(test-validation.md)](./feature/test-validation.md)

## 5. 공개 표면

Feature의 공개 표면은 App이 생성하는 Reducer·화면과 App이 해석할 delegate로 제한되며,
그 제약의 정본은 [Feature 패키지 규칙(feature.md)](../../package-rules/feature.md#공개-계약과-의존성)입니다.

## 6. 검토 체크리스트

- [ ] Feature가 화면이나 View 파일 수가 아니라 관심사 하나를 단위로 정의되었는가?
- [ ] 관심사가 여럿인 화면이 Feature를 여럿 조합하는가? 한 Feature가 여러 관심사를
      함께 쥐고 있지 않은가?
- [ ] Router-Feature가 화면 전환 외의 관심사를 함께 쥐지 않고 별개 Feature로 조합하는가?
- [ ] Router가 전환 단위로 삼는 목적지마다 그 상태를 소유하는 Feature 또는 Feature
      조합이 있는가?
- [ ] 화면의 Feature가 흐름의 다른 화면으로 가는 목적지 상태를 갖지 않고 `delegate`로만
      알리는가?
- [ ] 하위가 `delegate`로만 결과를 알리고, 상위가 하위 내부를 대신 운전하지 않는가?
- [ ] 여러 곳에서 쓰이는 관심사를 복제하지 않고 하나의 Feature로 각 상위가 조합하는가?
- [ ] Feature 하나의 단위 테스트에 주입하는 Test Double이 그 Feature의 관심사만큼으로
      유지되는가?
- [ ] 화면 Feature 테스트가 라우팅 결과가 아니라 `delegate` 방출까지만 검증하는가?
- [ ] 지속되는 Effect를 소유한 Feature에서 그 Effect의 취소를 단위 테스트로 검증할 수
      있는가?
- [ ] Feature의 공개 표면이 App이 생성하는 Reducer·화면과 delegate로 제한되는가?
- [ ] 화면 합성 Feature가 관심사 상태를 직접 선언하지 않는가?
- [ ] 공용 기능 Feature가 흐름을 참조하지 않는가?

## 관련 문서

- [아키텍처(architecture.md)](../../architecture.md)
- [TCA 컨벤션(README.md)](./README.md)
- [State 컨벤션(state.md)](./state.md)
- [Action 컨벤션(action.md)](./action.md)
- [Effect 컨벤션(effect.md)](./effect.md)
- [Navigation 컨벤션(navigation.md)](./navigation.md)
- [View 컨벤션(view.md)](../view.md)
- [UIComponent 컨벤션(ui-component.md)](../ui-component.md)
- [테스트 컨벤션(test.md)](../test.md)
- [Feature 패키지 규칙(feature.md)](../../package-rules/feature.md)

## 문서 변경 기준

Feature의 정의 단위, 관심사 판별 기준, 조합 규칙, 단위 테스트 검증 기준 또는 공개 표면
제약이 바뀔 때 수정합니다. `State`·`Action` 설계가 바뀌면 이 문서가 아니라
[State 컨벤션(state.md)](./state.md)·[Action 컨벤션(action.md)](./action.md)을, Reducer·Effect 작성 방식이
바뀌면 [Effect 컨벤션(effect.md)](./effect.md)을, Router의 전환 관심사 범위가 바뀌면
[Navigation 컨벤션(navigation.md)](./navigation.md)을 갱신합니다. Feature 패키지의 책임이나 의존
방향이 바뀌면 이 문서보다 아키텍처와 Feature 패키지 규칙을 먼저 갱신합니다.
