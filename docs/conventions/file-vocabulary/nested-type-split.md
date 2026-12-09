# 중첩 타입 분리

[Git It iOS 파일·형태 어휘 컨벤션(file-vocabulary.md)](../file-vocabulary.md)의 규칙 문서입니다.

타입에 중첩한 선언을 별도 파일로 나눌 때는 `{상위타입}+{중첩타입}.swift`를 사용하고,
파일 안에서는 `extension`으로 선언합니다.

```swift
// Example/ExampleDetail/SubViews/ExampleDetailScreen+SummaryView.swift
extension ExampleDetailScreen {
    struct SummaryView: View { ... }
}
```

모든 화면 전용 서브뷰가 같은 규칙을 씁니다 —
`<흐름>/<화면>/SubViews/<화면>Screen+<서브뷰>.swift`.
`Constant`는 예외로 파일을 나누지 않고 소유 View와 같은 파일에 둡니다
([View 내부 선언 컨벤션 — Constant(constant.md)](../view-declarations/constant.md)).

중첩할지 여부 자체는
[View 내부 선언 컨벤션 — View 내부 선언(internal-declarations.md)](../view-declarations/internal-declarations.md)가, 화면 전용
서브뷰를 만드는 기준은 [View 컨벤션 — 화면 전용 서브뷰(screen-subview.md)](../view/screen-subview.md)이 정합니다.
이 문서는 나눈 파일의 이름과 위치만 정합니다. UIComponent는 중첩 타입을 파일로 나누지
않습니다([UIComponent 컨벤션 — 폴더와 파일(folder-file.md)](../ui-component/folder-file.md)).
