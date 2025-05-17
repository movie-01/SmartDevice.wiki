# 10주차 Firebase

***

## 개요
* Firebase
* NTP
* 조도센서
* 실습

***

# Firebase
> Firebase는 **Google이 제공하는 백엔드 서비스 플랫폼(Backend-as-a-Service, BaaS)**이다. 서버 인프라를 따로 구축하지 않아도 모바일 앱이나 웹 애플리케이션 개발에 필요한 핵심 기능들을 제공해줘서, 특히 스타트업이나 소규모 팀, 프로토타입 개발에서 많이 사용된다.

***

## 🔍 Firebase의 특징
1. 서버리스(Serverless) 아키텍처
  * 서버 설정, 유지보수 없이 기능 구현 가능
  * 자동 스케일링 지원

2. 빠른 개발 속도
  * UI → 인증 → DB 연동까지 통합 도구 제공 → MVP 개발에 최적

3. 실시간 데이터 동기화
  * Realtime Database 또는 Firestore를 통해, 여러 사용자 간 데이터 실시간 반영 가능

4. Google 생태계와의 통합
  * Google Cloud Platform(GCP)과 자연스럽게 연동됨
  * BigQuery, Cloud Storage 등과 쉽게 연결

5. 무료 요금제 + 탄력적 유료 요금제
  * 초기에는 무료로 충분히 시작 가능, 이후 트래픽에 따라 유료 전환 가능


***

분야 | 예시
-- | --
모바일 앱 개발 (Android, iOS) | 실시간 채팅 앱, 푸시 알림 기반 서비스
웹 애플리케이션 | 로그인/회원가입 기능이 있는 SPA 웹사이트
스타트업 프로토타입 개발 | MVP 빠르게 개발할 때
게임 서비스 | 게임 데이터 동기화, 로그인, 실시간 알림
IoT 디바이스 연동 | 센서 데이터 실시간 전송/수신


***

# 🌐 NTP (Network Time Protocol)
> NTP(Network Time Protocol)는 인터넷을 통해 컴퓨터나 디바이스의 시간을 정확하게 동기화하는 프로토콜이다.
> 특히 IoT 기기나 분산 시스템, 로그 정렬, 보안 인증서 처리 등에서 정확한 시간 정보는 필수이므로 NTP는 매우 중요한 역할을 한다.

***

## 🔍 주요 특징
* UDP 포트 123 사용
* **계층적 구조(Stratum)**를 가짐
  * Stratum 0: GPS, 원자시계 (가장 정확한 시간원)
  * Stratum 1: Stratum 0과 직접 연결된 서버
  * Stratum 2: Stratum 1에서 동기화된 일반 클라이언트
* 일반적으로 수 밀리초 내외의 시간 정확도 제공
* 시간 왜곡 보정을 위해 지속적으로 시간 보정 수행

***

## ✅ 사용 사례
* 서버 간 로그 기록 시간 동기화
* IoT 디바이스의 실시간 센서 동작 타이밍 보정
* 보안 인증서 유효 기간 검증
* 분산 시스템의 시계 일치 유지

***

# 💡 조도 센서 (Light Sensor)
조도 센서는 주변 빛의 밝기(lux 단위)를 측정하는 센서로, 스마트 조명이나 환경 모니터링 등에 널리 사용된다.
가장 간단한 형태는 **LDR(Light Dependent Resistor)**이고, 고급형으로는 BH1750, TSL2561 같은 디지털 조도 센서가 있다.

***

센서 유형 | 설명
-- | --
LDR | 빛의 세기에 따라 저항이 변하는 아날로그 센서
광다이오드 / 광트랜지스터 | 빠른 반응 속도의 반도체 기반 센서
BH1750 / TSL2561 | lux 단위 디지털 출력, I2C 통신 방식 지원

***

## ✅ 사용 사례
* 스마트폰 밝기 자동 조절
* 자동 조명 제어 시스템
* 태양광 추적 장치
* 실내 환경 모니터링
* 스마트팜 조명 조절

***

## 코드 예시

```cpp
int sensorPin = A0;
int sensorValue = 0;

void setup() {
  Serial.begin(9600);
}

void loop() {
  sensorValue = analogRead(sensorPin);
  Serial.println(sensorValue);
  delay(500);
}
```

> 빛이 강해질수록 출력 값은 커진다 (범위: 0~1023)

***

## ✅ 팁
* LDR 센서는 저렴하지만 환경 노이즈에 취약
* **디지털 센서(BH1750 등)**는 정밀도와 안정성이 높아 프로젝트 품질을 향상시킴
* NTP와 함께 활용하면 시간대별 조도 변화 기록과 같은 응용도 가능

***

# 실습

## 준비물
* ESP32 보드
* ESP32 확장 쉴드
* 빛 감지 센서
* Firebase 계정 (구글 아이디 사용)

## 회로 연결
![image](https://github.com/user-attachments/assets/cd914693-3270-4468-ac04-ee0cc542b8f5)

***

## Firebase 프로젝트 설정

![image](https://github.com/user-attachments/assets/7531918f-ec03-498c-8f58-1dae71629397)

(1) 프로젝트 생성
* https://console.firebase.google.com/ 접속
* '프로젝트 시작하기' -> '프로젝트 만들 클릭" -> 프로젝트 이름 설정 -> 기본 설정 완료

***

![image](https://github.com/user-attachments/assets/89bac6a8-8e44-4e3f-8300-b2912b7a703b)

![image](https://github.com/user-attachments/assets/ff461b15-dfa2-440d-ae79-4cba34bba4c3)

![image](https://github.com/user-attachments/assets/e5deb1ac-0b2e-44ff-b41f-bb42d00117d5)

![image](https://github.com/user-attachments/assets/58ffe566-f070-4e2f-82f8-06d266b4c5f1)

(2) Realtime Database 생성
* 메뉴에서 ‘Build > Realtime Database’ 선택
* 테스트 모드로 설정
* 데이터베이스 URL 복사

***

![image](https://github.com/user-attachments/assets/4546addb-4b49-4b5f-add4-8b7951608639)

![image](https://github.com/user-attachments/assets/8b5116eb-bba3-4f4b-b249-f45975a92963)

![image](https://github.com/user-attachments/assets/6ea6c15c-ca0e-442d-b592-1aa016138437)

(3) 인증(Authentication)
* 익명(Anonymous) 로그인 설정을 활성화

***

![image](https://github.com/user-attachments/assets/f0c07bc9-b29d-4021-976b-5475d59ac6b8)

(4) 웹 API 키 확인
* 프로젝트 설정 > 일반 탭 > 웹 API 키 복사

***

## 라이브러리 설치

![img1](https://github.com/user-attachments/assets/3ca282b9-e0d8-4115-a4f0-dcc49571f565)

## 코드 작성

```cpp
#include <WiFi.h>
#include <FirebaseESP32.h>

//Provide the token generation process info.
#include "addons/TokenHelper.h"
//Provide the RTDB payload printing info and other helper functions.
#include "addons/RTDBHelper.h"

// Firebase 설정
#define FIREBASE_HOST "your_firebase_host"
#define FIREBASE_AUTH "your_firebase_auth"
#define WIFI_SSID "your_wifi_ssid"
#define WIFI_PASSWORD "your_wifi_password"

// 내장 LED 핀 설정
#define LED_PIN 2

// Firebase 객체 생성
FirebaseData firebaseData;

FirebaseAuth auth;
FirebaseConfig config;
bool signupOK = false;
unsigned long sendDataPrevMillis = 0;

void setup_wifi() {
  delay(10);
  // Wi-Fi 네트워크에 연결 시작
  Serial.println();
  Serial.print("연결 중인 Wi-Fi: ");
  Serial.println(WIFI_SSID);

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.println("Wi-Fi 연결됨");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
}

void setup() {
  // 시리얼 통신 초기화
  Serial.begin(115200);

  // WiFi 연결
  setup_wifi();

  // API 키를 할당합니다.(필수)
  config.api_key = FIREBASE_AUTH;

  //RTDB URL을 할당합니다.(필수)
  config.database_url = FIREBASE_HOST;

  /* Sign up */
  if (Firebase.signUp(&config, &auth, "", "")){
    Serial.println("ok");
    signupOK = true;
  }
  else{
    Serial.printf("%s\n", config.signer.signupError.message.c_str());
  }

  // 긴 실행 시간이 필요한 토큰 생성 작업을 위한 콜백 함수를 할당합니다.
  config.token_status_callback = tokenStatusCallback; 

  Firebase.begin(&config, &auth);
  Firebase.reconnectWiFi(true);
  // 내장 LED 핀 설정
  pinMode(LED_PIN, OUTPUT);

  // "/ledState" 경로를 0으로 초기화
  if (Firebase.ready() && signupOK)
  {
    if (Firebase.setInt(firebaseData, "/ledState", 0)){
      Serial.println("PASSED");
      Serial.println("PATH: " + firebaseData.dataPath());
      Serial.println("TYPE: " + firebaseData.dataType());
    }
    else {
      Serial.println("FAILED");
      Serial.println("REASON: " + firebaseData.errorReason());
    }
  }
}
void loop() {
  // Firebase.ready() 함수는 인증 작업을 처리하기 위해 반복적으로 호출되어야 합니다.
  if (Firebase.ready() && signupOK && \
  (millis() - sendDataPrevMillis > 2000 || sendDataPrevMillis == 0))
  {
    sendDataPrevMillis = millis();

    // Firebase에서 LED 상태 가져오기
    int ledState = 0;
    if (Firebase.getInt(firebaseData, "/ledState")) {
      if (firebaseData.dataType() == "int") {
        ledState = firebaseData.intData();
        Serial.println(ledState);
        if (ledState == 1) {
          digitalWrite(LED_PIN, HIGH);
        } else {
          digitalWrite(LED_PIN, LOW);
        }
      }
    }
    else {
        Serial.println(firebaseData.errorReason());
    }
  }
}
```

* #define FIREBASE_HOST "your_firebase_host"
> Firebase Realtime Database의 URL을 넣는 곳
> 좌측 메뉴에서 "Build" → "Realtime Database" 클릭
> 주소창에 보이는 데이터베이스 URL

* #define FIREBASE_AUTH "your_firebase_auth"
> 사용자의 Firebase 인증 토큰 또는 API 키
> 톱니바퀴 클릭 후, 프로젝트 설정 클릭하여 화면에 나오는 API 키