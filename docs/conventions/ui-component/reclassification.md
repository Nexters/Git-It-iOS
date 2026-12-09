# 재분류 기준

[Git It iOS UIComponent 컨벤션(ui-component.md)](../ui-component.md)의 규칙 문서입니다.

**폴더는 공개 계약이 바뀔 때만 옮깁니다.** 내부 구현에서 다른 컴포넌트를 쓰기
시작하거나 파일을 나누는 변경으로는 폴더가 바뀌지 않습니다.

계약 변경으로 역할이 바뀌면 이동을 rename과 함께 하나의 변경으로 처리하지 않고,
[네이밍 컨벤션 — rename과 설계·동작 변경 분리(rename.md)](../naming/rename.md)에 따라 계약 변경과 이동을
구분해 기록합니다.
