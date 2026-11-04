[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/back.svg)](https://github.com/BBD-AES/bbd-security-core)

# 경량 프레임워크 핵심 구현

[![문서 홈](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/home.svg)](https://github.com/BBD-AES/bbd-security-core/wiki/Home) [![API 명세](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/api.svg)](https://github.com/BBD-AES/bbd-security-core/wiki/API) [![아키텍처](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/architecture.svg)](https://github.com/BBD-AES/bbd-security-core/wiki/Architecture) ![핵심 구현](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/core-selected.svg)

<br>

![요청 처리 흐름](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/request-sequence.svg)

<br>

## 캐시 조회와 원본 전환

경량 프레임워크는 인증된 사용자의 `sub`로 Redis를 조회합니다. 캐시가 없거나 조회가 실패하면 User Service에서 원본을 가져와 캐시 저장을 시도합니다. 원본까지 확인할 수 없으면 해당 요청의 접근을 허용하지 않습니다.

<br><br>

## 사용자 정보 변경 반영

User Service가 변경된 사용자 정보를 DB에 저장하고 이전 Snapshot을 삭제합니다. 다음 인가 요청은 캐시 미스를 거쳐 변경된 정보를 조회합니다. 삭제 재처리는 [User Service의 핵심 구현](https://github.com/BBD-AES/user/wiki/Core-Implementation)에서 확인할 수 있습니다.

> [!NOTE]
> Redis 장애가 지속되는 동안에는 User Service로 원본 조회가 늘어납니다.

<br>

---

[![프로젝트 README](https://raw.githubusercontent.com/wiki/BBD-AES/bbd-security-core/assets/back.svg)](https://github.com/BBD-AES/bbd-security-core)
