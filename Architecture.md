[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/back.svg)](https://github.com/BBD-AES/bbd-security-core)

# 경량 프레임워크 아키텍처

[![문서 홈](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/home.svg)](https://github.com/BBD-AES/bbd-security-core/wiki/Home) ![아키텍처](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/architecture-selected.svg) [![핵심 구현](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/core.svg)](https://github.com/BBD-AES/bbd-security-core/wiki/Core-Implementation)

![구성 요소별 처리 흐름](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/flow.svg)

<br>

## 구성 요소와 책임

| 구성 | 역할 |
| --- | --- |
| 업무 서비스 | API에 필요한 역할을 @RequireRole로 선언 |
| 인가 Aspect | 인증된 사용자의 상태와 역할 검사 |
| Redis | UserSnapshot 우선 조회 |
| User Service 어댑터 | 캐시 미스나 조회 실패 시 원본 요청 |

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/back.svg)](https://github.com/BBD-AES/bbd-security-core)
