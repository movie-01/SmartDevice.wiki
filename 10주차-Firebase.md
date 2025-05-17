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

## 라이브러리 설치
