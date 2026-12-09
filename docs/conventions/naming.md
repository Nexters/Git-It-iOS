# Git It iOS 네이밍 컨벤션

**상태**: 정본

**작성일**: 2026-08-13

**최종 수정일**: 2026-08-31 (문서 간 중복 제거와 소유 문서 정리)

## 목적

이 문서는 [Constitution 원칙 10(constitution.md)](../../.specify/memory/constitution.md#10-책임과-문맥에-따른-네이밍)의 상세
적용 기준입니다. 프로젝트가 소유하는 공개 API와 패키지·선언 경계를 넘는 값의 이름을 검토할 때 사용합니다. 문서 우선순위, 문서 구조와 문서 간 참조
규칙은
[컨벤션 공통 원칙(README.md)](common/README.md)이 소유합니다.

이 문서의 예시는 판단 기준을 설명하기 위한 것이며, 특정 기능에서 사용한 이름을 다른 기능의 필수 접두어·접미어 또는 전역 어휘로 승격하지 않습니다.

## 1. 적용 범위

다음과 같이 프로젝트가 이름을 소유하는 선언과 값에 적용합니다.

- 패키지 밖으로 공개되는 타입, 프로토콜, 연산과 프로퍼티
- Domain·Data·Infrastructure 등 독립 경계가 정의하는 계약과 모델
- Adapter, initializer와 delegate를 통해 패키지 경계를 넘는 값
- 저장되거나 비동기 작업 이후 다시 해석되는 값
- 테스트 대역과 실행 환경별 구현이 함께 준수하는 프로젝트 소유 인터페이스

한 선언 안에서만 사용되고 문맥이 사라지지 않는 지역 변수와 매개변수에도 같은 책임 기준을 적용하되, 이미 타입이나 메서드가 제공하는 문맥을 이름에 반복할
필요는 없습니다. 외부 계약이 고정한 이름에는 [외부 고정 명칭 기준](#7-외부-고정-명칭과-공급자-중립-경계)을 우선 적용합니다.

## 2. 핵심 원칙

이름은 그 선언이 실제로 맡은 책임을 읽는 사람에게 먼저 알려야 합니다. 문맥은 필요한 최소만 남기고, 여러 이름을 표면적으로 통일하기보다 각 이름이
독립적으로 해석되는 것을 우선합니다.

### 2.1 실제 책임을 먼저 설명합니다

→ [실제 책임을 먼저 설명합니다(responsibility-first.md)](./naming/responsibility-first.md)

### 2.2 필요한 최소 문맥을 남깁니다

→ [필요한 최소 문맥을 남깁니다(minimal-context.md)](./naming/minimal-context.md)

### 2.3 표면적 통일보다 독립적인 해석을 우선합니다

→ [표면적 통일보다 독립적인 해석을 우선합니다(independent-reading.md)](./naming/independent-reading.md)

## 3. 선언 종류별 기준

같은 원칙을 적용해도 선언의 종류에 따라 드러내야 하는 것이 다릅니다. 타입은 책임, 계약은 약속, 연산은 동작, 모델은 다루는 대상, 경계 값은 그 경계의
의미를 드러냅니다.

### 3.1 공개 타입

→ [공개 타입(public-type.md)](./naming/public-type.md)

### 3.2 프로토콜과 계약

→ [프로토콜과 계약(protocol-contract.md)](./naming/protocol-contract.md)

### 3.3 연산

→ [연산(operation.md)](./naming/operation.md)

### 3.4 모델과 DTO

→ [모델과 DTO(model-dto.md)](./naming/model-dto.md)

### 3.5 경계를 넘는 값

→ [경계를 넘는 값(boundary-value.md)](./naming/boundary-value.md)

## 4. 패키지 문맥

이름은 [아키텍처의 패키지 책임(architecture.md)](../architecture.md#2-패키지-책임)을 넘어서지 않아야 합니다.

| 패키지 | 이름이 사용하는 주된 문맥 | 이름에 노출하지 않는 문맥 |
| --- | --- | --- |
| App | 실행 진입점, 앱 전체 Navigation, Feature↔Composition 연결 | Domain 규칙, Data·Infrastructure 구현 기술 |
| Composition | Adapter, 조립, 구현 선택, 객체 수명 | 새로운 비즈니스 규칙, Data 처리 정책 |
| Feature | 사용자 기능, Presentation 상태·Action·화면 흐름 | DTO, 저장·네트워크 기술, production 구현체 |
| Domain | 비즈니스 모델·정책·Use Case·외부 기능 계약 | 공급자, 서버 schema, 저장·플랫폼 기술 |
| Data | 획득·저장·캐시·동기화의 실행 역할, DTO | Domain 모델·Repository, Infrastructure 구체 타입, 전송·저장 기술 용어 |
| Infrastructure | 범용 플랫폼·라이브러리 기술 능력 | Domain·Data 의미, 서비스 고유 schema |
| UI | 디자인 토큰과 범용 UI 구성요소 | 특정 Feature 상태·업무 흐름·데이터 접근 |

패키지 이름을 접두어처럼 붙여 경계를 표시하지 않습니다. 대신 선언 자체가 소유하는 책임을 표현합니다. 패키지 밖에서 충돌하거나 오해할 실제 근거가 있을 때만
구분 문맥을 추가합니다. Domain·Data·Infrastructure 사이의 관심사 경계와 판정 기준은
[아키텍처 결정 기록 D-ARCH-004(architecture.md)](../architecture.md#9-아키텍처-결정-기록)가 소유합니다.

### Target과 소스 폴더

→ [Target과 소스 폴더(target-source-folder.md)](./naming/target-source-folder.md)

## 5. 접두어와 접미어

접두어·접미어는 다음 질문에 모두 답할 수 있을 때 사용합니다.

→ [접두어와 접미어(affixes.md)](./naming/affixes.md)

## 6. 축약과 약어

한 파일이나 target 안에서만 통하는 축약은 공개 API의 근거가 되지 않습니다.

→ [축약과 약어(abbreviation.md)](./naming/abbreviation.md)

## 7. 외부 고정 명칭과 공급자 중립 경계

외부 API, 서버 schema, 표준과 플랫폼이 고정한 고유 명칭은 원문 의미와 표기를 보존합니다.

→ [외부 고정 명칭과 공급자 중립 경계(external-names.md)](./naming/external-names.md)

외부 서비스·공급자 이름을 Data 공개 이름에 허용하는 기준의 정본은
[아키텍처 결정 기록 D-ARCH-004(architecture.md)](../architecture.md#9-아키텍처-결정-기록)입니다.

## 8. rename과 설계·동작 변경 분리

rename은 기존 책임과 동작을 유지한 채 식별자와 그 참조를 바꾸는 변경입니다.

→ [rename과 설계·동작 변경 분리(rename.md)](./naming/rename.md)

## 9. 허용·비허용 예

아래 이름은 판단 기준을 보여 주는 예시이며 프로젝트 전체에 그대로 사용해야 하는 식별자 목록이 아닙니다.

→ [허용·비허용 이름 예(examples.md)](./naming/examples.md)

## 10. 검토 체크리스트

### 책임과 문맥

- [ ] 선언의 책임을 한 문장으로 설명할 수 있는가?
- [ ] 이름의 각 단어가 실제 책임, 경계 또는 수명을 설명하는가?
- [ ] 공개 이름을 패키지·파일 문맥 없이 읽어도 다른 개념과 구분되는가?
- [ ] 타입이나 메서드가 이미 제공하는 문맥을 불필요하게 반복하지 않는가?

### 역할별 이름

- [ ] 타입·프로토콜·연산·모델 이름이 각각 실제 역할과 효과를 표현하는가?
- [ ] 저장·캐시·전송·외부 응답처럼 방향과 수명을 나타내는 수식어가 실제로 필요한가?
- [ ] 경계를 넘는 `id`, `reference`, `value`, `token`, `state`의 대상과 소유자가 명확한가?
- [ ] 포괄적인 `Manager`, `Service`, `Provider`, `Handler`가 여러 책임을 숨기지 않는가?

### 접두어·접미어·축약

- [ ] 공통 접두어·접미어가 소속이나 표면적 통일이 아니라 실제 구분을 제공하는가?
- [ ] 약어를 경계 밖의 독자도 오해 없이 원형으로 복원할 수 있는가?
- [ ] 표준 약어가 `Url`, `Id`, `Http`처럼 단어별 첫 글자만 대문자인 절충 표기 없이, 위치에 따라 전부 대문자이거나 전부 소문자인가?
- [ ] 특정 기능에서 채택한 이름을 다른 기능에 자동 적용하지 않았는가?

### 외부 계약과 변경 범위

- [ ] 외부 API·schema·플랫폼의 고정 명칭과 mapping을 보존하는가?
- [ ] 공급자 중립 경계에 공급자·저장 기술·실행 환경 용어가 새지 않는가?
- [ ] rename이 동작, 상태 수명, 책임, 의존 방향 또는 외부 계약 변경과 분리돼 있는가?
- [ ] 공개 API 영향, 호출부, Adapter, 테스트와 문서의 갱신 범위를 확인했는가?
- [ ] 예외가 있다면 Constitution 원칙 3에 따라 이유, 영향과 미검증 범위를 기록했는가?

## 관련 문서

- [프로젝트 헌법(constitution.md)](../../.specify/memory/constitution.md)
- [아키텍처(architecture.md)](../architecture.md)
- [테스트 컨벤션(test.md)](./test.md)

## 문서 변경 기준

프로젝트 소유 이름의 책임·문맥 판단, target과 폴더 이름, 외부 고정 명칭 또는 rename
범위 규칙이 바뀔 때 수정합니다. 패키지 책임이나 의존 방향이 바뀌면 이 문서보다
Constitution과 아키텍처를 먼저 갱신합니다.
