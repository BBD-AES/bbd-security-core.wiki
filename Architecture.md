[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/back.svg)](https://github.com/BBD-AES/bbd-security-core)

# 경량 프레임워크 아키텍처

[![문서 홈](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/home.svg)](https://github.com/BBD-AES/bbd-security-core/wiki/Home) [![API 명세](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/api.svg)](https://github.com/BBD-AES/bbd-security-core/wiki/API) ![아키텍처](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/architecture-selected.svg) [![핵심 구현](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/core.svg)](https://github.com/BBD-AES/bbd-security-core/wiki/Core-Implementation)

<br>

업무 서비스에서 사용자 상태와 역할을 확인하는 공통 인가 모듈입니다.

<br>

![경량 프레임워크의 세 가지 처리 경로](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/request-sequence.svg)

권한 확인은 Redis 조회에서 시작합니다. 캐시가 없으면 User Service를 통해 DB의 사용자 정보를 확인합니다.

<br>

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/back.svg)](https://github.com/BBD-AES/bbd-security-core)
