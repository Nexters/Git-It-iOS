# 진입점 파일

[Git It iOS 디렉터리·파일 컨벤션(directory-file.md)](../directory-file.md)의 규칙 문서입니다.

`@main`을 선언하는 실행 진입점 파일은 형태 폴더에 넣지 않고 소스 루트 바로 아래에
둡니다. 진입점은 종류가 아니라 target 자체를 대표하는 단 하나의 파일입니다.

```text
<패키지>/<소스 루트>/<앱 이름>App.swift
App/Example/ExampleApp.swift
```
