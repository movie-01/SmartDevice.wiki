# 7주차_ESP32 Web Server 실습 2

***

## 개요
* DHT11 온습도센서 제어
* 온습도 표시 텍스트기반
* 온습도 표시 웹서버
* Ngrok 웹서버(외부)

***

## DHT11 온습도센서 제어
🌡️ DHT11 온습도 센서 제어 및 외부 웹 서버 구축 🌐
> DHT11 온습도 센서를 이용하여 현재 온도와 습도를 측정하고, 이를 텍스트 기반으로 표시하며, 나아가 웹 서버를 통해 외부에서도 접근 가능하도록 구축하는 실습을 한다.

### 1. ⚙️ DHT11 온습도 센서 연결 방법
DHT11 센서는 비교적 저렴하면서도 널리 사용되는 온습도 측정 센서다.

![image](https://github.com/user-attachments/assets/f0c75f0d-6492-41ca-91dc-77f04f150e1f)

| DHT11 핀 | 설명           |
| :------- | :------------- |
| VCC      | 전원 공급을 담당한다. |
| Data     | 데이터 통신을 수행한다. |
| GND      | 접지를 담당한다. |

> ⚠️ 주의: DHT11 센서의 데이터 핀에는 풀업 저항이 필요할 수 있다.
> 만약 통신에 문제가 발생한다면 10kΩ 풀업 저항을 데이터 핀과 VCC 사이에 연결해 본다.

***

### 실습 준비
* ESP32 개발 보드
* ESP32 확장 실드
* DHT11 온습도 센서 모듈
* DHT Sensor Library by Adafruit (라이브러리 매니저에서 설치)
* ESPAsyncWebServer 및 Async TCP 라이브러리

***

라이브러리 매니저에서 "DHT sensor library" 검색하여 설치한다.

![image](https://github.com/user-attachments/assets/5757be06-c05b-4d38-bd4d-932b0f074732)

***

## 코드 작성
```cpp
#include <DHT.h>

#define DHTPIN 18         // DHT11 센서의 데이터 핀이 아두이노의 18번 핀에 연결되어 있음을 정의합니다.

// 사용 중인 센서 유형으로 변경하세요. DHT11, DHT22, DHT21
#define DHTTYPE DHT11     // DHT 센서의 유형을 DHT11로 정의합니다. 이 부분을 사용하는 센서에 맞게 변경해야 합니다.

DHT dht(DHTPIN, DHTTYPE); // DHT 클래스의 객체 'dht'를 생성합니다. 생성자는 핀 번호와 센서 유형을 인수로 받습니다.

void setup() {
  Serial.begin(115200); // 시리얼 통신을 115200 보오 레이트로 초기화합니다. 이를 통해 아두이노에서 컴퓨터로 데이터를 보낼 수 있습니다.
  dht.begin();          // DHT 센서를 초기화합니다. 이 함수는 센서와의 통신을 시작합니다.
}

void loop() {
  delay(2000);    // 2000 밀리초 (2초) 동안 프로그램을 일시 정지합니다. 이 간격으로 센서 값을 읽습니다.

  // 온도 및 습도 값 읽기
  float temperature = dht.readTemperature(); // DHT 센서로부터 섭씨 온도 값을 읽어와 'temperature' 변수에 저장합니다.
  float humidity = dht.readHumidity();   // DHT 센서로부터 습도 값을 읽어와 'humidity' 변수에 저장합니다.

  // 센서 값 출력
  Serial.print("온도: ");     // "온도: " 문자열을 시리얼 모니터에 출력합니다.
  Serial.print(temperature); // 읽어온 온도 값을 시리얼 모니터에 출력합니다.
  Serial.print(" °C, 습도: "); // " °C, 습도: " 문자열을 시리얼 모니터에 출력합니다.
  Serial.print(humidity);    // 읽어온 습도 값을 시리얼 모니터에 출력합니다.
  Serial.println(" %");      // "%" 기호와 개행 문자를 시리얼 모니터에 출력하여 각 측정값을 새로운 줄에 표시합니다.
}
```

### 💡참고 팁
> 이 코드는 DHT11 센서를 아두이노에 연결하고, 주기적으로 온도와 습도를 읽어들여 시리얼 모니터를 통해 사용자에게 보여주는 기본적인 예제다. 센서의 종류나 연결된 핀 번호가 다를 경우 #define 부분을 적절하게 수정해야 한다. 또한, DHT 라이브러리가 아두이노 IDE에 설치되어 있어야 컴파일 및 실행이 가능하다.

코드 작성 후, 시리얼 모니터(Ctrl+Shift+M)를 열어서 출력 결과를 확인한다.

![image](https://github.com/user-attachments/assets/cbff71c8-3d5d-4dbd-9d30-0eaea2308df9)

***

### 2. 🐍 텍스트 기반 온습도 측정
DHT11 센서로부터 온습도 데이터를 읽어와 터미널에 텍스트 형태로 표시하는 방법에 대한 설명이다. 필요한 라이브러리 설치 및 기본적인 코드 구조를 포함한다.

```cpp
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>

// Wi-Fi 정보 입력
const char* ssid = "와이파이_아이디";
const char* password = "와이파이_비밀번호";

// DHT 센서 설정
#define DHTPIN 18
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

// 웹서버 객체 생성
AsyncWebServer server(80);

// 온도 읽기 함수
String readDHTTemperature() {
  float t = dht.readTemperature();
  if (isnan(t)) {
    Serial.println("온도 읽기 실패");
    return "--";
  } else {
    Serial.print("온도: ");
    Serial.println(t);
    return String(t);
  }
}

// 습도 읽기 함수
String readDHTHumidity() {
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("습도 읽기 실패");
    return "--";
  } else {
    Serial.print("습도: ");
    Serial.println(h);
    return String(h);
  }
}

void setup() {
  Serial.begin(115200);
  dht.begin();

  // Wi-Fi 연결
  Serial.print("Wi-Fi 연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }
  Serial.println("\nWi-Fi 연결됨. IP 주소:");
  Serial.println(WiFi.localIP());

  // 루트 페이지: 텍스트로 온습도 정보 출력
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    String msg = "=== ESP32 온습도 정보 ===\n";
    msg += "온도: " + readDHTTemperature() + " °C\n";
    msg += "습도: " + readDHTHumidity() + " %\n";
    msg += "\n개별 확인: /temperature 또는 /humidity";
    request->send(200, "text/plain; charset=utf-8", msg);
  });

  // 온도 전용 요청 처리
  server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send(200, "text/plain; charset=utf-8", readDHTTemperature());
  });

  // 습도 전용 요청 처리
  server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send(200, "text/plain; charset=utf-8", readDHTHumidity());
  });

  server.begin();
}

void loop() {
  // 비동기 웹서버: loop 비워둠
}
```

***

### ❌ 하지만 다음과 같은 오류가 발생했다.

![image](https://github.com/user-attachments/assets/dac40bd3-3abc-433a-b45f-5a39cbab009f)

### 오류 발생 원인
> 이 오류는 ESPAsyncWebServer 라이브러리가 최신 ESP32 보드 패키지 버전과 호환되지 않아서 발생하는 문제다. 특히 ESP32의 최신 mbedtls 라이브러리에서 mbedtls_md5_starts_ret, mbedtls_md5_update_ret, mbedtls_md5_finish_ret 함수들이 제거되었거나 이름이 바뀌었기 때문이.

### 🔧 1. 해결책은 본인의 파일 탐색기(Win + E)를 킨 다음 아래와 같은 경로로 들어간다.

![image](https://github.com/user-attachments/assets/299b696f-2272-46d3-a705-a638062593ac)

C:\Users\home\Documents\Arduino\libraries\ESPAsyncWebServer\src\

### 🔧 2. WebAuthentication.cpp 파일을 메모장이나 VS Code로 연다.

### 🔧 3. 아래 사진과 같은 부분이 들어있는 코드 소스를 찾는다.((Ctrl + F) 찾기 단축키 활용)

![image](https://github.com/user-attachments/assets/88d5e4e6-6e4d-472f-a9b0-6ddc8ccf9c34)

```cpp
mbedtls_md5_starts_ret(&_ctx);
mbedtls_md5_update_ret(&_ctx, data, len);
mbedtls_md5_finish_ret(&_ctx, _buf);
```

### 🔧 4. 위 코드에서 _ret 부분을 전부 삭제한다.

### ✅ 정상적으로 해결한 장면이다

![image](https://github.com/user-attachments/assets/a72c53ad-60bf-4a63-864b-8350a89ce63a)

![image](https://github.com/user-attachments/assets/35ef7173-2487-498e-b0c4-d99ab36cb27d)

***

### 3. 🌐 온습도 표시 웹 서버 구축
Flask 프레임워크를 이용하여 측정된 온습도 데이터를 웹 페이지에 표시하는 웹 서버 구축 과정을 설명한다. Flask 설치 방법, 기본적인 웹 서버 코드 구조, 그리고 웹 페이지에 온습도 정보를 표시하는 방법을 포함한다.

라이브러리 매니저 "ESPAsyncWebServer" 검색 및 설치

![image](https://github.com/user-attachments/assets/be972c43-5705-4b16-900c-ea8511a56e7d)

## 코드 작성

```cpp
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>

// 실습 환경의 WIFI아이디와 비밀번호로 수정하세요.
const char* ssid = "KT_GiGA_0B4B";
const char* password = "xd7bze6905";

#define DHTPIN 18     // DHT 센서에 연결된 디지털 핀

// 사용 중인 센서 유형으로 변경하세요. DHT11, DHT22, DHT21
#define DHTTYPE    DHT11     // 
// 온습도 센서 객체 생성
DHT dht(DHTPIN, DHTTYPE);

// 80번 포트에서 AsyncWebServer 객체 생성
AsyncWebServer server(80);

// DHT 온도 읽기 함수
String readDHTTemperature() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  // 기본값으로 섭씨로 온도 읽기
  float t = dht.readTemperature();
  // 화씨로 온도 읽으려면 매개 변수를 true로 설정
  //float t = dht.readTemperature(true);
  // 읽기 실패 시 조기에 종료하고 다시 시도합니다.
  if (isnan(t)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(t);
    return String(t);
  }
}

// DHT 습도 읽기 함수
String readDHTHumidity() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(h);
    return String(h);
  }
}

// 인덱스 HTML 페이지
const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE HTML>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" 
    href="https://use.fontawesome.com/releases/v5.7.2/css/all.css" 
    integrity=
    "sha384-fnmOCqbTlWIlj8LyTjo7mOUStjsKC4pOpQbqyi7RrhN7udi9RwhKkMHpvLbHG9Sr" 
    crossorigin="anonymous">
  <style>
    html {
      font-family: Arial;
      display: inline-block;
      margin: 0px auto;
      text-align: center;
    }
    h2 { font-size: 3.0rem; }
    p { font-size: 3.0rem; }
    .units { font-size: 1.2rem; }
    .dht-labels {
      font-size: 1.5rem;
      vertical-align: middle;
      padding-bottom: 15px;
    }
  </style>
</head>
<body>
  <h2>ESP32 DHT Server</h2>
  <p>
    <i class="fas fa-thermometer-half" style="color:#059e8a;"></i>
    <span class="dht-labels">온도</span>
    <span id="temperature">%TEMPERATURE%</span>
    <sup class="units">&deg;C</sup>
  </p>
  <p>
    <i class="fas fa-tint" style="color:#00add6;"></i>
    <span class="dht-labels">습도</span>
    <span id="humidity">%HUMIDITY%</span>
    <sup class="units">&percnt;</sup>
  </p>
</body>
<script>
setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/temperature" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 온도 값을 업데이트합니다.
      document.getElementById("temperature").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/temperature", true);
  xhttp.send();
}, 2000); // 2초 간격으로 업데이트합니다.

setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/humidity" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 습도 값을 업데이트합니다.
      document.getElementById("humidity").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/humidity", true);
  xhttp.send();
}, 2000); //2초 간격으로 업데이트합니다.
</script>
</html>
)rawliteral";

// 플레이스홀더를 DHT 값으로 대체하는 함수
String processor(const String& var){
  if(var == "TEMPERATURE"){
    return readDHTTemperature();
  }
  else if(var == "HUMIDITY"){
    return readDHTHumidity();
  }
    return String();
}

void setup(){
  // 디버깅용 시리얼 포트 설정
  Serial.begin(115200);

  dht.begin();

  // Wi-Fi 연결
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Wi-Fi에 연결 중...");
}

// ESP32 로컬 IP 주소 출력
Serial.println(WiFi.localIP());

// 루트(/) 웹 페이지 라우팅
server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/html", index_html, processor);
});

// "/temperature" 엔드포인트에 대한 GET 요청 처리
server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTTemperature().c_str());
});

// "/humidity" 엔드포인트에 대한 GET 요청 처리
server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTHumidity().c_str());
});

// 서버 시작
server.begin();
}

void loop(){

}
```

***

### 코드 실행 결과

![image](https://github.com/user-attachments/assets/7bfdc64f-a6ac-4f16-81a6-f3803572b1e4)

![image](https://github.com/user-attachments/assets/0d24d9f8-4344-4969-bc6f-446249ad88c9)

***

### 💡참고 팁
이 코드는 ESP32를 Wi-Fi에 연결하고, DHT 센서로부터 온습도 데이터를 읽어와 웹 서버를 통해 사용자에게 제공한다. 웹 페이지는 주기적으로 ESP32에 현재 온습도 데이터를 요청하여 실시간으로 업데이트 된다. 사용자는 웹 브라우저를 통해 ESP32의 IP 주소에 접속하여 온습도 정보를 확인할 수 있다.

***

### 4. 🚇 Ngrok을 이용한 외부 웹 서버 접근 설정
로컬에서 실행 중인 웹 서버를 외부 네트워크에서 접근 가능하도록 해주는 Ngrok 서비스 설정 방법을 설명한다. Ngrok 설치 및 실행 방법, 그리고 외부에서 생성된 URL을 통해 웹 서버에 접근하는 방법을 포함한다.

***

### Ngrok 다운로드

* 1. 본인에게 맞는 운영체제로 설정한다.
* 2. 다운로드 버튼 클릭 및 설치

![image](https://github.com/user-attachments/assets/bf1a7eaa-7d1f-4c3c-92a1-73ba20c0872a)

* Ngrok 로그인을 하면 사진과 같이 나온 코드(인증키)를 저장한다.

![image](https://github.com/user-attachments/assets/9e69a00d-88e6-4fea-9dd0-e6421c469e5c)

* 위에 온습도 표시 웹 서버 구축 실습을 했던 IP를 가져와서 아래에 동일하게 입력한다.

![image](https://github.com/user-attachments/assets/202701d9-45df-4f80-a820-2cba1defca39)

```cpp
ngrok config add-authtoken <인증키>
```

```cpp
ngrok http <IP주소>
```

* 이런 화면이 나타나면 성공이다
* 주소를 복사해서 다른 사람에게 웹 서버를 공유해보자.
![image](https://github.com/user-attachments/assets/3526b0ec-0748-4f04-8b95-704741d3ba91)

