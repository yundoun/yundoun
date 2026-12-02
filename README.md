<div align="center">

## 윤도운 | Product Engineer

사업 정책을 데이터로 검증하고, 시뮬레이터와 운영 도구로 구현하고 있습니다.

</div>

---

### About Me

<img src="assets/ajd.png" height="64" >

#### 아정당 (아정네트웍스)
**Product Engineer (AI 전략 기획·실행)** · CXO 직속 운영개선팀<br>
<sub>2026.07 – 현재</sub>

CS 상담 현장의 문제를 직접 찾아 기획·개발·운영까지 맡고 있습니다. 상담사 인센티브 서비스와 상담 분석 도구를 만들고, 두 서비스를 사내 플랫폼으로 옮겨 사내 API로 공개했습니다.

**CS 인센티브 서비스** <sub>2026.07 – 현재 · React, TypeScript, Firebase, Chrome Extension, Snowflake</sub>
- 상담사가 CRM 계약서 화면에서 DB 난이도와 예상 인센티브를 바로 보는 Chrome 확장을 기획·개발하고, 전 센터에 배포하며 확장 전사 배포 절차 구축
- DB 등급·인센티브 계산 엔진 개발, CXO 개편안 비교 시뮬레이터를 함께 만들어 새 산식을 8월분 지급부터 적용
- 정책금·등급 기준·카드 설정·월 정산을 관리하는 어드민 웹 개발
- 정책서 변경 감시·이상 알림과 미등록 상품 경보로 지급 기준 누락 방지
- 상담사 신고 기능 기획·개발, 신고 유형 분석과 어뷰징 의심 건 데이터 검토

**상담 분석 도구** <sub>2026.09 – 현재 · Python, Whisper, Claude, Snowflake</sub>
- 상담 통화 받아쓰기(Whisper) → AI 분류(Claude) 파이프라인과 분류 결과 검수 화면 구축
- 고객 여정·상담사 지표·통화 녹취를 함께 보는 분석 도구 개발 (결과 비교·행동 비교·통화 찾기)
- 자동 재발신과 상담사 직접 재콜을 나눠 분석, 근거가 확인된 기준만으로 상담사 재콜 가이드 작성
- 상담사 지표 상관관계 분석 방식을 만들어 다른 팀에서도 같은 방식으로 분석

**두 서비스를 사내 플랫폼으로 확장 (cxo-ops)** <sub>2026.10 – 현재 · Next.js, TypeScript, PostgreSQL, MCP</sub>
- Firebase와 개인 PC에서 돌던 두 서비스를 사내 공용 플랫폼으로 이관하고 집계를 서버 배치로 전환
- 사내 서비스 API를 사내 전원에게 공개: 개인 토큰 발급·승인, 권한 범위, 사용 모니터링
- 사내 API를 AI 도구에서 바로 조회하는 원격 MCP 서버 구축·운영
- API 명세를 코드에서 자동 생성하고 실제 응답과 CI에서 대조, 응답 시험이 없는 API는 머지 차단
- 흩어진 상담사 명단을 한 곳으로 통합하고, 이를 기준으로 화면 권한 규칙과 근태 대시보드 구축

<br/>

---

<br/>


<img src="assets/pineone.png" height="32">&nbsp;&nbsp;<img src="assets/coolstay.png" height="32">

#### 파인원커뮤니케이션즈
**Frontend Developer** · 꿀스테이/웹개발팀<br>
<sub>2024.07 – 2026.07</sub>

숙박 플랫폼 **꿀스테이**의 CMS·PMS·파트너 앱·결제/인증 웹뷰 등 웹서비스 전 영역을 개발했습니다. 본업과 병행하여, 팀 내 비효율을 발견하고 AI와 자동화로 해결하는 도구를 자발적으로 만들었습니다.

- 백엔드 API 문서가 없어 매번 사람에게 물어봐야 하는 병목을 해결하기 위해, 분석 파이프라인을 설계하고 사내 문서 사이트 + 검색 서버를 개발·배포
- 반복되는 개발 업무 4가지를 명령어 한 줄로 실행할 수 있는 자동화 스킬로 설계·구축
- 신규 웹 사업 방향을 검증하기 위해 실제 API에 연동된 프로토타입을 직접 만들어 경영진에게 제시

---

### Public Projects

| 프로젝트 | 설명 |
|-----------|------|
| [**Energy Factory**](https://github.com/WorkStudyLab/energy-factory-frontend) | 개인 프로젝트. 아키텍처 설계 후 구현은 AI에 위임하여 풀스택 서비스 완성. React, Spring Boot, MySQL, Redis |
| [**Portfolio**](https://yundoun.vercel.app/home) | 포트폴리오 사이트. 회사 실무 포함 전체 프로젝트 상세 확인 가능 |

---

### Tech Stack

#### 직접 다루는 기술
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"> <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white"> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"> <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white">

#### AI와 협업하여 사용하는 기술
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white"> <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white"> <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white"> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white"> <img src="https://img.shields.io/badge/MCP-4A154B?style=for-the-badge&logo=anthropic&logoColor=white"> <img src="https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white"> <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black"> <img src="https://img.shields.io/badge/Chrome_Extension-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white">

#### AI 도구
<img src="https://img.shields.io/badge/Claude_Code-191919?style=for-the-badge&logo=anthropic&logoColor=white"> <img src="https://img.shields.io/badge/Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white">

---

### Contact

<div align="center">
<a href="mailto:ehdns1133@naver.com"><img src="https://img.shields.io/badge/Email-03C75A?style=for-the-badge&logo=naver&logoColor=white"/></a> <a href="https://github.com/yundoun"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/></a> <a href="https://yundoun.vercel.app/home"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white"/></a> <a href="https://ehdnsdlek.tistory.com/"><img src="https://img.shields.io/badge/Blog-FF5722?style=for-the-badge&logo=tistory&logoColor=white"/></a>
</div>
