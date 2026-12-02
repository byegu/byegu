<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="백엔드 개발자 강병구. 화면에 보인 결과를 데이터까지 따라가 확인합니다. 완료라고 말하기 전에 요청이 나갔나, DB에 반영됐나, 다른 사람 화면에도 보이나를 확인합니다.">
</picture>

Java와 Spring Boot로 API를 만듭니다. 인증과 인가, 외부 서비스 연동, 센서 데이터 수신처럼 요청 하나가 여러 곳을 거치는 일을 주로 맡았습니다.

버튼을 누르면 화면은 금방 바뀝니다. 저는 그 뒤에 요청이 정말 나갔는지, DB에 무엇이 남았는지, 다른 사람 화면에도 같은 값이 보이는지를 확인합니다.

## 프로젝트

팀 프로젝트에서 제가 맡은 부분을 적었습니다. 수상은 모두 팀 단위입니다.

<a href="projects/signull.md"><img src="assets/cover-signull.webp" width="100%" alt="Signull. 시험장의 AI 안경이 내는 신호를 잡아, 의심 자리를 감독관에게 알립니다. 2026년 10월부터 11월, 6인, 백엔드와 DB. SSAFY 자율 프로젝트 발표회 1등."></a>

**Signull**에서는 백엔드와 DB를 맡았습니다.

- 같은 센서 로그를 두 번 보내도 한 번만 쌓이게 했습니다. 메시지 계약을 먼저 쓰고, 수신 API와 로그 재생 도구를 만들었습니다.
- 현장을 본 감독관이 화면에서 바로 회신하게 했습니다. 교시가 끝난 뒤에 온 회신은 보고서의 새 판으로 남습니다.
- 감독관 권한은 서버가 시험과 배정된 고사실 단위로 다시 확인합니다.

[Signull에서 한 일 자세히 보기](projects/signull.md)

<table>
<tr>
<td width="50%" valign="top">
<a href="projects/dodam.md"><img src="assets/cover-dodam.webp" width="100%" alt="도담. 아이의 그림과 AI 대화를 보호자가 리포트로 살펴봅니다."></a>
<p><b>도담</b><br>2026.07 – 08, 6인, 백엔드<br>SSAFY 공통 프로젝트 우수상</p>
<p>보호자와 아이의 관계를 서버에서 확인해, 아동 ID만 바꿔서는 남의 기록이 열리지 않게 했습니다. AI 분석이나 PDF 생성이 실패해도 아이가 끝낸 그림 활동은 그대로 남습니다.</p>
<p><a href="projects/dodam.md">한 일 보기</a> &nbsp; <a href="https://github.com/byegu/dodam">저장소</a></p>
</td>
<td width="50%" valign="top">
<a href="projects/bulleoyo.md"><img src="assets/cover-bulleoyo.webp" width="100%" alt="불러요. 여러 밴드가 함께 여는 공연의 예매, 입장, 수익 정산."></a>
<p><b>불러요</b><br>2026.08 – 10, 5인, 팀장과 프론트엔드<br>Kaia Kairos 테스트넷에서 시연</p>
<p>지갑 서명이 끝나도 결제 상태는 늦게 반영될 수 있습니다. 완료로 보는 경우를 셋으로 정하고, 재시도는 조회부터 다시 하게 했습니다. 결제 화면 회귀 테스트 31개로 고정했습니다.</p>
<p><a href="projects/bulleoyo.md">한 일 보기</a> &nbsp; <a href="https://github.com/byegu/bulleoyo">저장소</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="projects/no24.md"><img src="assets/cover-no24.webp" width="100%" alt="NO24. 온라인 도서 쇼핑몰의 검색과 계층형 카테고리."></a>
<p><b>NO24</b><br>2024.03 – 05, 6인, 백엔드<br>NHN Academy 최종발표회 대상</p>
<p>Elasticsearch로 도서명, 저자, ISBN 같은 여러 속성을 한 번에 찾는 검색을 만들었습니다. 계층형 카테고리는 화면마다 필요한 만큼만 돌려주도록 응답을 나눴습니다.</p>
<p><a href="projects/no24.md">한 일 보기</a> &nbsp; <a href="https://github.com/nhnacademy-be5-no24/no24-shop">서버 저장소</a> &nbsp; <a href="https://github.com/nhnacademy-be5-no24/no24-frontend">검색 저장소</a></p>
</td>
<td width="50%" valign="top">
<a href="projects/roadai.md"><img src="assets/cover-roadai.webp" width="100%" alt="도로시설물 훼손 탐지. 횡단보도와 과속방지턱의 온전, 훼손 상태를 YOLOv8s로 구분한 연구. mAP50 0.8057."></a>
<p><b>도로시설물 훼손 탐지</b><br>2024, 3인, 데이터 전처리와 모델 학습<br>논문경진대회 장려상 (공동저자)</p>
<p>원본 라벨이 이미지와 맞지 않아, Segmentation 좌표로 YOLO 라벨을 다시 만든 뒤 학습했습니다. 지표는 보관된 팀 학습 실행의 값입니다.</p>
<p><a href="projects/roadai.md">한 일 보기</a></p>
</td>
</tr>
</table>

## 기술

프로젝트에서 직접 쓴 것만 적었습니다.

<img src="assets/stack.webp" width="100%" alt="서버: Java, Spring Boot, Spring Security, JPA, QueryDSL, JWT. 데이터와 검색: PostgreSQL, Flyway, MySQL, Redis와 Lua, Elasticsearch. 연동: MQTT, REST, SSE. 화면: React, TypeScript, Web3Auth. 검증: JUnit, Testcontainers, Vitest, GitLab CI. 모델 학습: Python, YOLOv8s. 개발과 협업: Git, Docker, Jenkins, GitHub Actions.">

## 수상과 자격

| 날짜 | 내용 |
| :-- | :-- |
| 2026.11 | SSAFY 15기 자율 프로젝트 발표회 1등 (Signull, 팀) |
| 2026.08 | SSAFY 공통 프로젝트 우수상 (도담, 팀) |
| 2025.02 | 2024 한국소프트웨어종합학술대회 학부생/주니어 논문경진대회 장려상 (공동저자) |
| 2024.05 | NHN Academy 정규과정 최종발표회 대상 (NO24, 팀) |

정보처리기사, SQLD, TOEIC Speaking IH, SSAFY SW 역량평가 A등급

## 학습 기록

Java로 푼 알고리즘 문제와 풀이를 [Algorithm 저장소](https://github.com/byegu/Algorithm)에 쌓고 있습니다.

<a href="https://solved.ac/profile/rkdqudrn07"><img src="https://mazassumnida.wtf/api/v2/generate_badge?boj=rkdqudrn07" alt="rkdqudrn07의 solved.ac 프로필" width="320"></a>

<details>
<summary>GitHub 활동 기록</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/activity-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/activity-light.svg">
  <img src="assets/activity-light.svg" alt="GitHub 기여 기록" width="100%">
</picture>
<sub><a href="https://github.com/Platane/snk">snk</a> 사용.</sub>

</details>
