# 지원서 질문 관리 ID 구조
위 질문 구조는 여러 조합 및 확장이 가능합니다.

1. 질문 번호
2. 있다 없다 구분 ( 단, T/F 형 질문이 아닌 경우 False(0)으로 Defatult
- 단, 확장 가능하게 새로운 케이스가 존재한다면 ENUM NUMBER 1,2,3,4로 Case처리할 수 있음.
3. 하위 질문 번호 ( 하위 번호는 10 이하로 설계해야 가능함 )

![image 132](https://github.com/JNU-econovation/econo-recruit/assets/54030889/e960a2c5-6459-4fdf-80ba-c1210d7e29de)

해당 질문은 Client JSON으로 관리하도록 합니다. 이 경우, 다른 개발자들이 UI를 바꾸지 않고 JSON의 데이터만 바꾸면 자동으로 UI가 변경되게 됩니다.
