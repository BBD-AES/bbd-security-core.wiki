[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/back.svg)](https://github.com/BBD-AES/bbd-security-core)

# API 명세

[![문서 홈](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/home.svg)](https://github.com/BBD-AES/bbd-security-core/wiki/Home) ![API 명세](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/api-selected.svg) [![아키텍처](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/architecture.svg)](https://github.com/BBD-AES/bbd-security-core/wiki/Architecture) [![핵심 구현](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/core.svg)](https://github.com/BBD-AES/bbd-security-core/wiki/Core-Implementation)

<br>

## 공통 인가 인터페이스

경량 프레임워크는 업무 서비스에 포함되는 라이브러리입니다. HTTP 엔드포인트를 직접 노출하지 않습니다.

| 인터페이스 | 사용 방법 |
| --- | --- |
| `@RequireRole` | 업무 API 또는 서비스에 필요한 역할을 선언 |
| `GET /api/v1/users/internal/snapshot?keycloakSub={sub}` | 캐시 미스나 Redis 조회 실패 시 User Service에 원본 요청 |

호출 계약은 [UserSnapshotHttpClient](https://github.com/BBD-AES/bbd-security-core/blob/main/src/main/java/com/bbd/securitycore/adapter/out/http/UserSnapshotHttpClient.java)에서 확인할 수 있습니다.

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/back.svg)](https://github.com/BBD-AES/bbd-security-core)
