# 한국투자증권 Open API 분석 보고서

## 실시간 온라인 트레이딩 앱 개발 가능성 평가

**분석 일자**: 2026-01-29
**분석 대상**: 한국투자증권 KIS Developers Open API

---

## 1. 개요

한국투자증권은 **국내 증권사 최초**로 2022년 4월부터 Open API를 제공하고 있으며, 개인 투자자와 개발자들이 자동화된 트레이딩 시스템을 구축할 수 있도록 지원합니다.

**결론: 실시간 온라인 트레이딩 앱 개발이 가능합니다.**

---

## 2. API 기술 사양

### 2.1 통신 방식

| 방식 | 용도 | 특징 |
|------|------|------|
| **REST API** | 주문, 조회, 계좌 관리 | HTTP 기반, 표준적인 요청/응답 |
| **WebSocket** | 실시간 데이터 스트리밍 | 양방향 통신, 실시간 시세/체결 |

### 2.2 인증 방식

- **OAuth 2.0** 기반 인증
- App Key + App Secret으로 Access Token 발급
- 토큰 유효기간: **24시간**
- 토큰 재발급 제한: **1분당 1회**

### 2.3 API 호출 제한

| 항목 | 제한 |
|------|------|
| REST API | **초당 20회** (권장: 15회) |
| 토큰 발급 | 1분당 1회 |
| WebSocket | 무한루프 호출 시 자동 차단 |

> ⚠️ 한국투자증권은 **슬라이딩 윈도우** 방식으로 호출 유량을 제한합니다. 경계점에서 요청이 몰리면 제한에 걸릴 수 있으므로 실제 개발 시 초당 15회로 설정하는 것이 권장됩니다.

---

## 3. 지원 상품군

### 3.1 국내 시장
- ✅ **국내주식** (KOSPI, KOSDAQ)
- ✅ **국내채권**
- ✅ **국내선물옵션**
- ✅ **ELW**
- ✅ **ETF/ETN**

### 3.2 해외 시장
- ✅ **해외주식** (미국, 중국, 일본, 베트남 등)
- ✅ **해외선물옵션**
- ✅ **해외시세**

---

## 4. 주요 API 기능

### 4.1 주문 관련 (REST API)

```
[국내주식]
├── 주식현금주문 (매수/매도)
├── 주식주문 정정/취소
├── 정정취소 가능 주문내역 조회
└── 일별 주문체결 현황 조회

[해외주식]
├── 해외주식 매수/매도 주문
├── 해외주식 주문 정정/취소
└── 해외주식 주문체결 조회
```

### 4.2 계좌/잔고 관련 (REST API)

```
├── 계좌 잔고 조회
├── 예수금 조회
├── 체결 내역 조회
├── 주문 가능 금액/수량 조회
└── 보유 종목 현황 조회
```

### 4.3 실시간 데이터 (WebSocket)

```
├── 실시간 체결가
├── 실시간 호가 (매수/매도 10호가)
├── 실시간 체결 통보
├── 실시간 주문 체결 알림
└── 실시간 잔고 변동 알림
```

---

## 5. 개발 환경

### 5.1 지원 환경

| 환경 | 용도 | 서버 설정 |
|------|------|----------|
| **모의투자 (VPS)** | API 테스트, 알고리즘 검증 | `svr="vps"` |
| **실전투자 (PROD)** | 실제 거래 | `svr="prod"` |

### 5.2 지원 언어 및 라이브러리

**공식 지원:**
- Python (공식 샘플 코드)
- Postman Collection

**커뮤니티 라이브러리:**
- **Python**: [python-kis](https://github.com/Soju06/python-kis)
- **Java**: [finance.kis_api](https://github.com/youhogeon/finance.kis_api)
- **Kotlin/Java**: [kt_kisopenapi](https://github.com/devngho/kt_kisopenapi)

---

## 6. 실시간 트레이딩 앱 아키텍처 제안

### 6.1 권장 아키텍처

```
┌─────────────────────────────────────────────────────────────┐
│                    Frontend (App/Web)                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ 실시간 시세  │  │  주문 UI    │  │  포트폴리오  │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│                    Backend Server                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ Rate Limiter│  │Token Manager│  │ WS Manager  │         │
│  │ (15 req/s)  │  │(24h refresh)│  │(reconnect)  │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│              한국투자증권 KIS Developers API                  │
│  ┌─────────────────────┐  ┌─────────────────────┐          │
│  │     REST API        │  │     WebSocket       │          │
│  │  (주문, 조회)        │  │  (실시간 시세)       │          │
│  └─────────────────────┘  └─────────────────────┘          │
└─────────────────────────────────────────────────────────────┘
```

### 6.2 핵심 구현 포인트

#### 1) Rate Limiting (쓰로틀링)
```python
# 초당 15회 제한 구현 예시
import time
from collections import deque

class RateLimiter:
    def __init__(self, max_calls=15, period=1.0):
        self.max_calls = max_calls
        self.period = period
        self.calls = deque()

    async def acquire(self):
        now = time.time()
        while self.calls and self.calls[0] < now - self.period:
            self.calls.popleft()

        if len(self.calls) >= self.max_calls:
            sleep_time = self.calls[0] + self.period - now
            await asyncio.sleep(sleep_time)

        self.calls.append(time.time())
```

#### 2) WebSocket 자동 재연결
```python
# WebSocket 연결 복구 로직
class WebSocketManager:
    def __init__(self):
        self.subscriptions = set()  # 구독 중인 종목

    async def on_disconnect(self):
        # 자동 재연결
        await self.reconnect()
        # 기존 구독 복구
        for symbol in self.subscriptions:
            await self.subscribe(symbol)
```

#### 3) 토큰 자동 갱신
```python
class TokenManager:
    def __init__(self):
        self.token = None
        self.expires_at = None

    async def get_token(self):
        if self.is_expired():
            await self.refresh_token()
        return self.token

    def is_expired(self):
        # 만료 1시간 전에 갱신
        return time.time() > (self.expires_at - 3600)
```

---

## 7. 장점 및 제한사항

### 7.1 장점

| 항목 | 설명 |
|------|------|
| **포괄적인 상품 지원** | 국내/해외 주식, 선물옵션, 채권 등 |
| **실시간 WebSocket** | 실시간 체결가, 호가, 주문 체결 알림 |
| **모의투자 환경** | 리스크 없이 API 테스트 가능 |
| **OAuth 2.0 인증** | 표준화된 보안 인증 방식 |
| **활발한 커뮤니티** | 다양한 언어의 오픈소스 라이브러리 |
| **LLM 친화적** | ChatGPT, Claude 연동을 위한 샘플 코드 |

### 7.2 제한사항

| 항목 | 설명 | 대응 방안 |
|------|------|----------|
| **초당 호출 제한** | 20회/초 (권장 15회) | Rate Limiter 구현 |
| **토큰 발급 제한** | 1분당 1회 | 토큰 캐싱 및 사전 갱신 |
| **WebSocket 제한** | 무한루프 호출 시 차단 | 적절한 구독 관리 |
| **슬라이딩 윈도우** | 경계점 요청 몰림 시 제한 | 여유 있는 호출 간격 |

---

## 8. 개발 단계별 로드맵

### Phase 1: 기초 인프라 (2-3주)
- [ ] API 인증 모듈 구현
- [ ] Rate Limiter 구현
- [ ] 기본 REST API 래퍼 개발
- [ ] 모의투자 환경 테스트

### Phase 2: 실시간 기능 (2-3주)
- [ ] WebSocket 연결 관리자 구현
- [ ] 실시간 시세 구독 기능
- [ ] 자동 재연결 로직
- [ ] 실시간 체결 알림

### Phase 3: 주문 시스템 (2-3주)
- [ ] 주문 생성/수정/취소 기능
- [ ] 잔고 및 포트폴리오 조회
- [ ] 주문 체결 이력 관리
- [ ] 에러 핸들링

### Phase 4: UI/UX (3-4주)
- [ ] 실시간 차트 구현
- [ ] 호가창 UI
- [ ] 주문 입력 화면
- [ ] 포트폴리오 대시보드

### Phase 5: 고급 기능 (선택)
- [ ] 알고리즘 트레이딩
- [ ] 백테스팅 시스템
- [ ] 알림 서비스
- [ ] 다중 계좌 지원

---

## 9. 결론 및 권장사항

### 9.1 최종 평가

| 평가 항목 | 점수 | 비고 |
|----------|------|------|
| API 완성도 | ★★★★★ | 주문, 조회, 실시간 모두 지원 |
| 문서화 | ★★★★☆ | 공식 문서 + 커뮤니티 자료 풍부 |
| 개발 편의성 | ★★★★☆ | 다양한 언어 라이브러리 존재 |
| 안정성 | ★★★★☆ | 2022년부터 운영, 안정적 |
| 확장성 | ★★★★★ | 국내/해외 다양한 상품 지원 |

### 9.2 권장사항

1. **모의투자로 시작**: 반드시 모의투자 환경에서 충분한 테스트 후 실전 전환
2. **Rate Limiting 필수**: 슬라이딩 윈도우 방식을 고려하여 초당 15회 이하로 제한
3. **커뮤니티 라이브러리 활용**: python-kis 등 검증된 라이브러리 사용 권장
4. **WebSocket 연결 관리**: 자동 재연결 및 구독 복구 로직 필수
5. **토큰 관리 자동화**: 만료 전 자동 갱신 로직 구현

---

## 10. 참고 자료

### 공식 자료
- [KIS Developers 공식 포털](https://apiportal.koreainvestment.com/intro)
- [공식 GitHub 샘플 코드](https://github.com/koreainvestment/open-trading-api)
- [한국투자증권 Open API 서비스 안내](https://securities.koreainvestment.com/main/customer/systemdown/OpenAPI.jsp)

### 커뮤니티 자료
- [python-kis 라이브러리](https://github.com/Soju06/python-kis)
- [Java 라이브러리](https://github.com/youhogeon/finance.kis_api)
- [Kotlin/Java 라이브러리](https://github.com/devngho/kt_kisopenapi)
- [WikiDocs 트레이딩 예제](https://wikidocs.net/book/7847)

### 개발 참고
- [쓰로틀링 대응 가이드](https://hky035.github.io/web/kis-api-throttling/)
- [자동매매 시스템 튜토리얼](https://tgparkk.github.io/stock/2025/03/08/auto-stock-1-init.html)

---

*본 문서는 한국투자증권 Open API를 활용한 실시간 트레이딩 앱 개발 가능성 검토를 위해 작성되었습니다.*
