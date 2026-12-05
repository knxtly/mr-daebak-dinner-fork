# Mr. Daebak Dinner 🍽️

소프트웨어공학 수업 프로젝트: 기념일 디너 주문·조리·배달 관리 웹 서비스.

> GCP에 배포해 운영했음. 현재 종료 상태

## 기능

- **고객**: 회원가입/로그인, 디너 주문, 주문 내역, 재주문, AI 챗 주문
- **직원**: 요리사(조리 시작/완료), 배달(시작/완료), 재고 관리
- **규칙**
  - 상태: `ORDERED → COOKING → COOKED → DELIVERING → DELIVERED`
  - 샴페인 디너는 SIMPLE 스타일 불가
  - 재고 부족 시 주문 거절 (주문·재고 차감은 한 트랜잭션)
  - 누적 5회 주문 시 VIP, 10% 할인

## AI 챗 주문

- 로컬 오픈웨이트 모델(Ollama `gemma3:12b`)로 대화 → 주문 수량 파싱
- JSON Schema로 출력 형식 강제
- 파싱 결과도 서버에서 주문 규칙 재검증

## 스택

Java 17 · Spring Boot 3.5 · JPA · Thymeleaf · PostgreSQL · Docker · Ollama

## 실행

사전 준비: Docker, [Ollama](https://ollama.com) (`ollama pull gemma3:12b`)

`.env` 생성

```
POSTGRES_DB=mrdaebak
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your-password
SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/mrdaebak
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=your-password
OLLAMA_API_BASEURL=http://host.docker.internal:11434
```

```bash
docker compose up --build
```

## 한계

- `ddl-auto=create`여서 서버 재시작 시 데이터 초기화
- AI 주문 정확도 정량 평가 없음
