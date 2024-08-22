## Notion
- https://parkcymil.notion.site/Naru-Airlines-0729f9656db44fa4891a17f3c0366425

## Business logic
### 항공편 운항 규칙
- 모든 항공편은 접두사 **NR** + **항공편 번호**(Flight number) 로 식별된다.
- 항공편 번호로 허용된 범위는 다음과 같다:
   - NR100 ~ NR199 : 정규 비행
   - NR200 ~ NR299 : 비정규 비행

### 항공편 일정 관리
- 서버에서 주기적으로 새로운 항공편 일정을 추가한다.
  - 출발 날짜 30일 전부터 생성
- 비행기가 출발하면 해당 항공편 일정은 삭제된다.