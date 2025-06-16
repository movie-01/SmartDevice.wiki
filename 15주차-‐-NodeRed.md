# 15주차 - NodeRed

***

## 개요
* NodeRed
* inject 노드
* 메시지 객체와 debug노드
* function 노드
* AWS NodeRed

***

# 🌀 Node-RED란?
> Node-RED는 브라우저 기반의 시각적 프로그래밍 툴로, JavaScript 런타임인 Node.js 위에서 실행된다. 사물인터넷(IoT), API 연동, 데이터 흐름 자동화 등 다양한 응용에 사용되며, **플로우(flow)**라 불리는 블록 연결 방식으로 동작한다.

* 개발 언어: JavaScript (백엔드 Node.js)
* 주요 특징:
  * 브라우저 기반의 드래그 앤 드롭 방식 UI
  * MQTT, HTTP, WebSocket, AWS 등 다양한 노드 제공
  * 커스터마이징이 쉬운 Function 노드 제공

***

# 🧩 주요 노드 구성 요소
## 1️⃣ Inject 노드 (inject)
> Inject 노드는 플로우 실행의 시작점 역할을 하며, 메시지를 수동 또는 주기적으로 **강제로 주입(inject)**할 수 있는 노드다.

* 용도: 테스트용 메시지 입력, 일정 주기 데이터 흐름 시작 등
* 설정 예시:
  * payload: 문자열, 숫자, JSON 등 다양한 형식 지정 가능
  * timestamp: 현재 시간 주입
* 활용 예시
```cpp
[inject: timestamp] → [function: 데이터 가공] → [debug: 출력]
```


***

2️⃣ 메시지 객체 (msg)
Node-RED에서는 각 노드를 통과하는 데이터 단위를 **메시지 객체 msg**로 정의한다. JavaScript 객체 형태이며, 기본적으로 다음과 같은 속성을 가진다

속성 | 설명
-- | --
msg.payload | 핵심 데이터 내용
msg.topic | 메시지 주제 또는 분류 키워드
msg._msgid | 내부 메시지 식별자 (자동 생성)

예시:
```cpp
{
  "payload": "Hello, world!",
  "topic": "greeting"
}
