# 로컬 서버에 들어온 낯선 출처의 요청

### `mongodb-mcp-server@3.2.2` · 선택적 HTTP 전송의 Host/Origin 검증

> `127.0.0.1`에 바인딩한 MCP 서버가 **요청의 Host/Origin은 확인하지 않았다.** 통제된 Chrome 실험에서 사설 주소의 시험 페이지가 로컬 MCP에 도달했고, 합성 MongoDB 데이터의 마커를 읽었다.

**어떤 경로였나**

```mermaid
flowchart TD
    A["사설 주소의 시험 페이지"] --> B["같은 호스트명의 DNS 응답<br/>사설 IP → 127.0.0.1"]
    B --> C["Chrome이 로컬 MCP로 요청"]
    C --> D["Host/Origin 검사 없이 도구 실행"]
    D --> E["합성 DB 마커를 시험 수집기에서 확인"]
```

*DNS 리바인딩은 같은 웹 주소가 나중에 다른 IP를 가리키게 만드는 방식이다. 위 그림은 실제 서비스가 아닌 한 시험 장비의 재현을 나타낸다.*

## 출발점: 바인딩 주소와 요청 출처

`--transport http`는 루프백에 바인딩한다. 이는 다른 컴퓨터의 **직접 연결**을 막는 설정이다. 그러나 브라우저가 로컬 서버에 보낸 요청의 출처까지 확인해 주지는 않는다. [MCP HTTP 명세](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports#security-warning)가 DNS 리바인딩을 막기 위해 `Origin` 검증을 요구하는 이유다.

코드에서는 바인딩 주소 확인은 있었지만, 이 경로의 요청 Host/Origin 검사는 비어 있었다. 그래서 **헤더를 바꿔도 도구가 실행되는지**, 이어서 **브라우저에서도 같은 경로가 열리는지** 나눠 확인했다.

## 검증 경로

| 단계 | 관찰 | 이 단계로 알 수 있는 것 |
| --- | --- | --- |
| [Host/Origin 네 조합](public_receipts/default_http_result.json)으로 `initialize` 요청 | **4/4가 `200`** | 서버의 요청 헤더 검사가 빠짐 |
| 외부 Host·Origin으로 두 HTTP 경로의 `find` 호출 | **합성 마커 반환** | 단순 연결을 넘어 DB 읽기 도구까지 실행 |
| 사설 주소 페이지를 통제된 Chrome에서 열기 | DNS 캐시 만료 뒤 루프백 도달, **시험 수집기에서 마커 확인** | [브라우저 결과](public_receipts/browser_results_redacted.json)로 경로 확인 |
| 공용 인터넷 출처로 같은 시도 | 브라우저의 public-address 제어가 차단 | 공용 출처 공격은 이 실험으로 입증되지 않음 |

## 배운 점

- **루프백 바인딩과 출처 검사는 서로 다른 경계다.** 서버가 로컬에서만 듣더라도 브라우저의 로컬 요청은 별도로 판단해야 한다.
- **HTTP `200`만으로 브라우저 공격을 주장할 수 없다.** 헤더 실험 다음에 실제 Chrome과 합성 데이터 마커로 확인했다.
- **성립 조건을 결과와 함께 써야 한다.** 이 재현은 기본 `stdio`가 아닌 *선택적 HTTP 전송*과 사설 주소 페이지 조건에서 이뤄졌다.

**대응:** 기본 `stdio` 사용, 또는 HTTP 앞단에서 Host/Origin 검증과 인증을 적용한다. [비밀 헤더 가드 대조](public_receipts/header_guard_result.json)에서는 무토큰 요청이 `403`이었다.

**공개 상태:** 비공개 제보 `GHSA-956r-x8xm-h433`은 유지관리자가 종료했다. 3.3.0의 관련 코드는 **2026-11-14 대조 시점**에 바뀌지 않았다. 실제 고객 데이터나 공용 인터넷 출처의 성공은 주장하지 않는다.

## 자료

| 파일 | 확인할 내용 |
| --- | --- |
| [HTTP 헤더 대조](public_receipts/default_http_result.json) | 네 조합의 초기화 응답과 두 도구 경로의 합성 마커 |
| [Chrome 결과](public_receipts/browser_results_redacted.json) | 창을 띄운 실행·headless 실행·공용 출처 차단 대조 |
| [헤더 보호 대조](public_receipts/header_guard_result.json) | 토큰 유무에 따른 `403`/`200` |
| [상세 기술 기록](TECHNICAL_OVERVIEW_KO.md) | 코드 위치, 재현 조건, 대응과 제보 상태 |

브라우저 JSON은 제보용 결과에서 시험 장비 주소·호스트명·원시 네트워크 배열을 제거한 축약본이다. 실행 가능한 리바인딩 페이지는 공개하지 않았다.
