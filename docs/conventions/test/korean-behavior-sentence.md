# 테스트 함수 이름은 한국어 동작 문장으로 작성합니다

[Git It iOS 테스트 컨벤션(test.md)](../test.md)의 규칙 문서입니다.

Swift Testing의 테스트 함수는 backtick 식별자를 사용해 다음 순서로 작성합니다.

```text
조건 또는 사용자 행동 + 관찰 가능한 결과
```

```swift
@Test
func `조회 실패 뒤 재시도는 같은 입력으로 다시 조회한다`() async {
    // ...
}

@Test
func `삭제 실패는 목록과 삭제 모드를 유지한다`() async throws {
    // ...
}
```

- `testFetchItems`, `성공한다`, `정상 동작한다`처럼 의도나 결과가 불명확한 이름을
  사용하지 않습니다.
- 구현 절차보다 외부에서 관찰할 수 있는 상태, 반환 값, 오류, 위임과 호출 계약을
  이름에 드러냅니다.
- `HTTP`, `URL`, `Protocol`, `loading`, `delegate`처럼 코드와 직접 대응해야 의미가
  정확한 식별자·API 이름은 원문을 유지할 수 있습니다. 나머지 문장은 한국어로
  작성합니다.
- `@Suite`의 표시 이름은 검증 대상과 범위를 한국어로 설명합니다. 테스트 타입과
  helper, Mock, Test Double의 Swift 식별자는 영어 이름을 유지합니다.

XCTest UI 자동화는 discovery를 위한 `test` 접두어를 유지하고 나머지를 한국어로
작성합니다.

```swift
func test_주요_버튼은_상태가_바뀌어도_높이를_유지한다() {
    // ...
}
```
