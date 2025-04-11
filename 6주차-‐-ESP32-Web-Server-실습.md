# 6주차 - ESP32 Web Server 실습

***

## 개요
* ESP32 Wi‐Fi 모드
* 웹서버
* 웹서버 구축 실습 코드

***


## 📡 ESP32 Wi‐Fi 모드
> ESP32는 Wi-Fi 및 Bluetooth를 모두 지원하는 강력한 SoC(System on Chip)로, 다양한 무선 통신 기능을 제공한다. 그 중 Wi-Fi는 IoT 개발에 있어서 핵심적인 역할을 하며, ESP32는 3가지 주요 Wi-Fi 모드를 지원한다. 이 모드를 이해하면 네트워크 연결 방식에 따라 적절한 설정이 가능해진다.

* STA 모드: 기존 WiFi 네트워크에 클라이언트로 접속
* AP 모드: ESP32 자체가 WiFi 네트워크 제공 (Soft AP)

https://github.com/movie-01/SmartDevice/wiki/6%EC%A3%BC%EC%B0%A8_%EC%B0%B8%EA%B3%A0-%E2%80%90-ESP32-Wi%E2%80%90Fi-%EB%AA%A8%EB%93%9C

***

## 🌐 웹서버
> 웹서버는 **클라이언트(브라우저 등)**로부터의 요청을 받아, 웹페이지나 데이터 등을 응답해주는 소프트웨어 또는 시스템을 말한다. 일반적으로 HTTP 또는 HTTPS 프로토콜을 사용하며, 웹 개발과 IoT 시스템에서 핵심적인 역할을 수행한다.

https://github.com/movie-01/SmartDevice/wiki/6%EC%A3%BC%EC%B0%A8_%EC%B0%B8%EA%B3%A0-%E2%80%90-%EC%9B%B9%EC%84%9C%EB%B2%84

***

## 웹서버 구축 실습 코드
> ESP32가 지정된 Wi-Fi에 연결하고, 포트 80에서 웹서버를 구동하며, 클라이언트(브라우저 등)가 접속하면 "Hello from ESP32!"라는 텍스트를 전송하고 연결을 종료한다.

```cpp
#include <WiFi.h> // ESP32 Wi-Fi 기능을 사용하기 위한 라이브러리 포함

// 접속할 Wi-Fi 네트워크의 SSID(이름)와 비밀번호
const char* ssid = "YourSSID";
const char* password = "YourPassword";

// 웹서버 객체 생성 (포트 80번 사용 - 기본 HTTP 포트)
WiFiServer server(80);

void setup() {
  Serial.begin(115200); // 시리얼 통신 시작 (디버깅용)

  WiFi.begin(ssid, password); // 지정한 SSID와 비밀번호로 Wi-Fi 네트워크에 접속 시도

  // Wi-Fi 연결이 완료될 때까지 대기
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting..."); // 연결 상태 출력
  }

  // 연결 완료 후 ESP32의 IP 주소 출력
  Serial.println(WiFi.localIP());

  // 웹서버 시작
  server.begin();
}

void loop() {
  // 클라이언트가 접속했는지 확인 (있다면 client 객체로 반환)
  WiFiClient client = server.available();

  // 클라이언트가 존재하면
  if (client) {
    // 클라이언트에게 간단한 메시지 전송
    client.println("Hello from ESP32!");

    delay(10); // 짧은 대기 (데이터 전송 시간 확보)

    // 클라이언트 연결 종료
    client.stop();
  }
}
```

### 💡 참고 팁
* 공유기로 실습을 해도 괜찮지만 휴대폰 핫스팟 기능을 통해 실습하는 방법이 비교적 간단하다.
* 브라우저에서 http://<ESP32_IP> 로 접속하면 텍스트 메시지를 받을 수 있다.
* 이 구조를 확장하면 HTML 페이지나 JSON 응답, REST API 등을 구현할 수 있다.

***
