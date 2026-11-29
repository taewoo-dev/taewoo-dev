# 김태우 · TaeWoo Kim

Python으로 백엔드를 만듭니다. AI가 짠 코드를 리뷰할 때 자주 확인하는 규칙들을 Taut로 검사하고 있습니다.

## 대표 프로젝트

### [taut](https://github.com/taewoo-dev/taut) · Python 아키텍처 검사 CLI

FastAPI에서 JSON 응답 모델을 빠뜨린 경우와 HTML 페이지를 `Response`로 반환한 경우를 나란히 테스트합니다. DB 세션을 열어 둔 채 외부 API를 호출하는 코드도 검사합니다.

[응답 모델 예제](https://github.com/taewoo-dev/taut/tree/main/examples/response-model) · [DB 세션 예제](https://github.com/taewoo-dev/taut/blob/main/tests/fixtures/rules/runtime/transaction_violation.py) · [PyPI](https://pypi.org/project/pytaut/) · [릴리스](https://github.com/taewoo-dev/taut/releases)

<details>
<summary>터미널 데모 보기</summary>

<img src="https://raw.githubusercontent.com/taewoo-dev/taut/main/docs/launch/assets/architecture-demo.gif" alt="FastAPI 라우터의 잘못된 import를 Taut가 찾아내고, 서비스 레이어를 거치도록 수정한 다음 검사를 통과하는 화면" width="620">

[같은 데모 실행하기](https://github.com/taewoo-dev/taut#try-the-demo)

</details>

### [ORM-Performance-Test](https://github.com/taewoo-dev/ORM-Performance-Test) · FastAPI 부하 실험

사용자와 게시글을 다루는 API를 세 가지 방식으로 만들고 Locust로 부하를 걸었습니다. 당시 전체 P95는 SQLAlchemy 30ms, Tortoise ORM 26ms, EdgeDB 16ms였습니다. EdgeDB 쪽은 DB 엔진도 달라서 실행 조건과 실패 건수를 함께 남겼습니다.

[실험 결과](https://github.com/taewoo-dev/ORM-Performance-Test/blob/main/PERFORMANCE_RESULTS.md) · [실행 가이드](https://github.com/taewoo-dev/ORM-Performance-Test/blob/main/QUICK_START.md)

## 연락처

[이메일](mailto:twin9774@gmail.com) · [포트폴리오](https://www.notion.so/22302f7b1a0580a1b35ac021ff4459e0)
