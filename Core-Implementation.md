[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/back.svg)](https://github.com/BBD-AES/bbd-security-core)

# 공통 인가와 UserSnapshot 조회

[![문서 홈](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/home.svg)](https://github.com/BBD-AES/bbd-security-core/wiki/Home) [![아키텍처](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/architecture.svg)](https://github.com/BBD-AES/bbd-security-core/wiki/Architecture) ![핵심 구현](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/core-selected.svg)

토큰은 사용자를 식별하는 데 사용합니다. 업무 API에 접근할 수 있는지는 User Service가 관리하는 상태와 역할을 기준으로 판단합니다.

**구현 사례 바로가기**

[![첫 번째 구현 사례](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/case-1.svg)](#캐시와-원본-조회) [![두 번째 구현 사례](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/case-2.svg)](#공통-모듈-적용)

<br><br>

![핵심 구현 처리 흐름](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/flow.svg)

<br>

## 캐시와 원본 조회

캐시 적중 시 업무 서비스에서 User Service까지 네트워크를 오가는 호출을 줄입니다. 캐시가 없거나 Redis 조회가 실패하면 HTTP Interface로 User Service를 호출합니다. 원본도 확인할 수 없으면 해당 요청의 접근을 허용하지 않습니다.

## 공통 모듈 적용

업무 서비스는 필요한 역할을 `@RequireRole`로 선언합니다. 사용자 조회와 역할 검사는 경량 프레임워크가 처리하므로 각 서비스에서 같은 검사 로직을 다시 구현할 필요가 없습니다.

<br>

> [!NOTE]
> **운영 조건**
>
> 원본 조회는 Redis 장애 중에도 권한을 확인하기 위한 경로입니다. 장애가 지속되면 User Service 호출이 늘어날 수 있습니다.

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/back.svg)](https://github.com/BBD-AES/bbd-security-core)
