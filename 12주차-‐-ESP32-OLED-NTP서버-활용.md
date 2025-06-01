# 12주차 - ESP32 OLED NTP서버 활용

***

## 개요
* OLED 디스플레이
* NTP (Network Time Protocol) 서버
* 실습

***

## 🖥 OLED 디스플레이
> OLED(Organic Light Emitting Diode) 디스플레이는 백라이트 없이도 자체 발광이 가능한 디스플레이로, 밝기와 대비가 뛰어나며, 전력 소모가 낮고 얇은 구조를 갖는 것이 특징이다.

* 아두이노와 자주 사용하는 모델은 0.96인치 128x64 해상도의 I2C 방식 OLED 디스플레이다.

***

## 🧩 주요 특징

항목 | 설명
-- | --
해상도 | 일반적으로 128x64 또는 128x32
통신 방식 | I2C (4핀: VCC, GND, SCL, SDA) 또는 SPI
전압 | 3.3V ~ 5V 범용 지원 (레벨 시프터 내장 모델 존재)
장점 | 얇고, 밝고, 선명한 출력 / 다양한 각도에서 잘 보임 / 낮은 소비 전력
크기 | 소형 (0.91", 0.96", 1.3" 등)
대표 칩셋 | SSD1306, SH1106 등

***

## 🕓 NTP (Network Time Protocol) 서버

> **NTP(Network Time Protocol)**는 컴퓨터나 IoT 기기들이 인터넷을 통해 시간 정보를 정확하게 동기화할 수 있도록 해주는 통신 프로토콜이다.

* UTC(협정 세계시)를 기준으로 수천 개의 시간 서버와 클라이언트가 계층 구조로 구성되어, 초 단위 이하의 정확한 시각 데이터를 제공한다.

***

## 📌 주요 특징

항목 | 내용
-- | --
표준 포트 번호 | UDP 123번 포트 사용
시간 정확도 | 일반 인터넷 환경: 수 ms ~ 수십 ms, LAN 환경: 수 μs 단위
동기화 방식 | 계층 구조 (Stratum) 기반
사용 계층 구조 | Stratum 0 ~ Stratum 15
동작 방식 | 요청-응답 기반 (Client가 서버에 시간 요청 후 보정)

***


## 실습

* ESP32
* ESP32 확장 실드
* OLED 디스플레이

![image](https://github.com/user-attachments/assets/c545624b-13f4-4fef-9067-560e91f8cbdc)

***

1. 아두이노 IDE 라이브러리 설치

![image](https://github.com/user-attachments/assets/63f50b3d-99cd-4f92-b3b3-c9e9dbf7a723)

***

## 코드 작성 - “Hello, World!”를 두 가지 크기의 글자로 번갈아 표시

```cpp
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 32

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);

void setup() {
  Serial.begin(9600);

  // OLED 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("SSD1306 오류");
    while (true);
  }

  // OLED 디스플레이 클리어
  display.clearDisplay();
}

void loop() {
  // "Hello, World!"를 크기가 다른 세 개의 텍스트로 표시
  display.clearDisplay();
  
  // 크기 6의 폰트로 텍스트 표시
  display.setTextSize(1);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);
  display.println("Hello, World!");

  // 크기 8의 폰트로 텍스트 표시
  display.setTextSize(2);
  display.setTextColor(WHITE);
  display.setCursor(0, 15);
  display.println("Hello, World");

  display.display();
  delay(2000);
}
```

***

## 결과
![test1](https://github.com/user-attachments/assets/36765386-d71c-4cdf-b898-fff8b07a15e1)

***

## 코드 작성 - NTP서버 활용 OLED에 실시간 시계표시

```cpp
#include <WiFi.h>  // WiFi 통신을 위한 라이브러리
#include <time.h>  // 시간과 관련된 함수를 위한 라이브러리

#include <Adafruit_GFX.h>      // 디스플레이를 위한 그래픽 라이브러리
#include <Adafruit_SSD1306.h>  // SSD1306 OLED 디스플레이를 위한 라이브러리
// SSD1306 디스플레이 객체 초기화
Adafruit_SSD1306 display = Adafruit_SSD1306(128, 32, &Wire, -1);

const char* ssid = "Your_SSID";          // 여기에 사용하는 WiFi 네트워크 이름 (SSID)을 입력하세요
const char* password = "Your_Password";  // 여기에 사용하는 WiFi 네트워크 비밀번호를 입력하세요

int GMTOffset = 60 * 60 * 9;  // 시간 오프셋 설정, 한국은 UTC/GMT +9입니다.
int daylightOffset = 0;       // 국가에서 서머타임을 사용하는 경우 오프셋 값을 설정하세요.

const String weekDays[7] = { "Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat" };  // 요일 이름 배열

void setup() {
  Serial.begin(115200);  // 디버깅을 위한 시리얼 통신 시작

  // SSD1306 디스플레이 초기화
  if (!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println(F("SSD1306 초기화 실패"));
    while (1)
      ;  // 디스플레이 초기화에 실패하면 프로그램 실행 중지
  }

  delay(2000);                  // 2초 동안 대기
  display.clearDisplay();       // 디스플레이 지우기
  display.setTextSize(1);       // 텍스트 크기를 1로 설정
  display.setCursor(0, 0);      // 커서 위치를 디스플레이 왼쪽 위 모서리로 설정
  display.setTextColor(WHITE);  // 텍스트 색상을 흰색으로 설정

  WiFi.begin(ssid, password);  // 제공된 SSID와 비밀번호를 사용하여 WiFi 네트워크에 연결
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting...");
  }

  Serial.println("Connected to Wi-Fi!");
  // 시간 설정을 위한 NTP 서버 설정
  configTime(GMTOffset, daylightOffset, "pool.ntp.org", "time.nist.gov");
}

void loop() {

  // 현재 시간 가져오기
  time_t rawtime = time(nullptr);
  struct tm* timeinfo = localtime(&rawtime);

  // 시리얼 모니터에 날짜 출력
  Serial.print(timeinfo->tm_mday);
  Serial.print("/");
  Serial.print(timeinfo->tm_mon + 1);
  Serial.print("/");
  Serial.print(timeinfo->tm_year + 1900);

  Serial.print(" ");

  // 시리얼 모니터에 시간 출력
  Serial.print("Time: ");
  Serial.print(timeinfo->tm_hour);
  Serial.print(":");
  Serial.print(timeinfo->tm_min);
  Serial.print(":");
  Serial.println(timeinfo->tm_sec);

  // OLED 디스플레이 초기화
  display.clearDisplay();
  display.setTextSize(3);
  display.setTextColor(WHITE);
  display.setCursor(0, 0);

  // 시간 출력
  if (timeinfo->tm_hour < 10)
    display.print("0");
  display.print(timeinfo->tm_hour);

  display.print(":");

  if (timeinfo->tm_min < 10)
    display.print("0");
  display.print(timeinfo->tm_min);

  display.print(":");

  // 초 출력
  display.setTextSize(2);
  display.setCursor(102, 5);

  if (timeinfo->tm_sec < 10)
    display.print("0");
  display.print(timeinfo->tm_sec);

  // 날짜 출력
  display.setTextSize(1);
  display.setCursor(0, 25);
  display.print(timeinfo->tm_mday);
  display.print("/");
  display.print(timeinfo->tm_mon + 1);
  display.print("/");
  display.print(timeinfo->tm_year + 1900);

  display.print(" ");
  display.print(weekDays[timeinfo->tm_wday]);

  // 디스플레이에 표시
  display.display();

  delay(1000);
}
```

***

## 결과

![test2](https://github.com/user-attachments/assets/bf154fb1-222f-4207-8beb-f16bfc030ab2)