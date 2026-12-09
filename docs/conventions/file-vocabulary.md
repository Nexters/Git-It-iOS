# Git It iOS 파일·형태 어휘 컨벤션

**상태**: 초안

**작성일**: 2026-08-31

**최종 수정일**: 2026-09-22 (UIComponent는 컴포넌트에 딸린 선언을 한 파일에 두는 규칙 반영)

## 목적

이 문서는 한 Swift 파일이 정의할 수 있는 타입 개수와 파일 이름 규칙, 그리고 각
패키지의 1뎁스 형태 폴더가 사용할 수 있는 **형태 어휘의 정본**을 정의합니다. 폴더가
몇 뎁스까지 허용되는지, 1뎁스가 형태이고 2뎁스가 관심사라는 배치 축 자체는
[디렉터리·파일 컨벤션(directory-file.md)](./directory-file.md)이 소유합니다. 이 문서는 그 폴더 **안에
놓이는 파일**의 이름·개수 규칙과, 형태 폴더 자리에 쓸 수 있는 **이름의 목록**만
소유합니다. 문서 우선순위, 문서 구조와 문서 간 참조 규칙은
[컨벤션 공통 원칙(README.md)](common/README.md)이 소유합니다.

## 1. 적용 범위

적용합니다.

- `sources/Projects/<패키지>/` 아래 production·test Swift 소스 파일 이름과 파일당
  타입 개수
- [디렉터리·파일 컨벤션 — 1뎁스 — 형태 폴더(directory-file.md)](./directory-file.md#4-1뎁스--형태-폴더와-feature-흐름-단위)가 정의하는 1뎁스
  형태 폴더 자리에 쓸 수 있는 이름의 목록

적용하지 않습니다.

- 폴더 뎁스, 소스 루트 계산과 타입 패밀리 폴더 판단 기준 —
  [디렉터리·파일 컨벤션(directory-file.md)](./directory-file.md)이 소유합니다.
- View 내부 선언을 중첩할지 여부 —
  [View 내부 선언 컨벤션 — View 내부 선언(internal-declarations.md)](./view-declarations/internal-declarations.md)가 소유합니다.

## 2. 파일 규칙

파일은 타입을 찾는 주소입니다. 타입 하나를 파일 하나에 두고, 중첩 타입 분리·확장·프리뷰·테스트처럼 하나의 타입에 여러 파일이 필요한 경우에만 정해진 이름
규칙으로 나눕니다.

### 2.1 파일 하나에 타입 하나

→ [파일 하나에 타입 하나(one-type-per-file.md)](./file-vocabulary/one-type-per-file.md)

### 2.2 중첩 타입 분리

→ [중첩 타입 분리(nested-type-split.md)](./file-vocabulary/nested-type-split.md)

### 2.3 기존 타입 확장

→ [기존 타입 확장(extension.md)](./file-vocabulary/extension.md)

### 2.4 중첩할 수 없는 타입

→ [중첩할 수 없는 타입(non-nestable-type.md)](./file-vocabulary/non-nestable-type.md)

### 2.5 프리뷰 전용 타입

→ [프리뷰 전용 타입(preview-type.md)](./file-vocabulary/preview-type.md)

### 2.6 테스트 파일 이름

→ [테스트 파일 이름(test-file-name.md)](./file-vocabulary/test-file-name.md)

## 3. 패키지별 형태 어휘

아래 표가 형태 폴더 이름의 정본입니다.

→ [패키지별 형태 어휘(shape-vocabulary.md)](./file-vocabulary/shape-vocabulary.md)

## 4. 검토 체크리스트

- [ ] 파일 밖에서 참조되는 최상위 타입이 파일당 하나인가? (UIComponent는 중첩할 수 없는
      보조 타입과 프리뷰 전용 타입을 컴포넌트 파일에 함께 둡니다.)
- [ ] 파일 이름이 타입 이름과 정확히 일치하는가?
- [ ] 중첩 타입 분리 파일이 `{상위타입}+{중첩타입}.swift`인가? UIComponent에는 분리 파일이 없는가?
- [ ] 기존 타입 확장 파일이 `{확장 대상}+{주제}.swift`이고 포괄어를 쓰지 않았는가?
- [ ] 테스트 파일 이름이 `<대상>Tests.swift`이고 공유 Double이 `TestDoubles/`에 있는가?
- [ ] 형태 폴더 이름이 이 문서 §3의 표에 있는가? 표에 없으면 같은 PR에서 표를
      갱신했는가?
- [ ] 형태 폴더 이름이 복수형 PascalCase인가?

## 관련 문서

- [디렉터리·파일 컨벤션(directory-file.md)](./directory-file.md)
- [테스트 컨벤션(test.md)](./test.md)
- [View 컨벤션(view.md)](./view.md)
- [View 내부 선언 컨벤션(view-declarations.md)](./view-declarations.md)
- [UIComponent 컨벤션(ui-component.md)](./ui-component.md)

## 문서 변경 기준

파일당 타입 개수, 파일 이름 규칙 또는 패키지별 형태 어휘가 바뀔 때 수정합니다. 폴더
뎁스와 소스 루트 계산 방식이 바뀌면 이 문서보다
[디렉터리·파일 컨벤션(directory-file.md)](./directory-file.md)을 먼저 갱신합니다.
