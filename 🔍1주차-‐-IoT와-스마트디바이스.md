# 🔍1주차 - IoT와 스마트디바이스

***

## 📋개요
* IoT(Internet of Things)
* 스마트디바이스
* 스마트디바이스의 처리 장치
* ESP32 기반 개발 보드
* IoT 및 스마트디바이스 관련 직업
* IoT 직무를 위한 필요한 기술 스택

***

## 🌐IoT(Internet of Things)

### 1. 정의
* 사물(Things) + 인터넷(Internet)
* 사람의 개입 없이 사물들이 인터넷에 연결되어 데이터를 주고받으며 자동으로 작동하는 기술을 의미한다.
* 센서, 네트워크, 클라우드 컴퓨팅, AI 등의 기술과 결합하여 다양한 산업과 일상생활에서 활용된다.

### 2. 예시
* 🏠 스마트 홈: 스마트 조명, 스마트 냉장고, 스마트 도어락 등
* 🏋️‍♂️ 헬스케어: 스마트 워치, 웨어러블 건강 모니터링 기기
* 🌆 스마트 시티: 교통 신호 자동 제어, 환경 센서, 공공 안전 시스템

### 3. 구조
![image](https://github.com/user-attachments/assets/c0312c4a-1f83-4fd1-bbe1-e5ed4fe104a4)

***

## 📱스마트디바이스
### 1. 정의
* 인터넷 또는 네트워크에 연결되어 사용자와 상호 작용한다.
* 다양한 기능을 수행하는 지능형 전자 기기를 의미한다.
* 일반적으로 센서, 프로세서, 소프트웨어, 네트워크 연결 기능을 갖추고 있다.
* 데이터를 수집하고 분석하여 자동으로 동작하거나 사용자 명령을 수행한다.

### 2. 사례
![image](https://github.com/user-attachments/assets/f9b46c96-4514-44fb-bebd-fa43e0fa91ed)

***

## ⚙️스마트디바이스의 처리 장치

### 1. CPU (Central Processing Unit, 중앙처리장치)
* 컴퓨터의 핵심 부품으로, 프로그램을 실행하고 명령을 처리하는 역할을 담당한다.
* 연산과 제어를 수행하며, 컴퓨터 시스템의 모든 작업을 관리한다.
* 예시: 인텔의 Core i7 또는 AMD의 Ryzen 7 프로세서.

***

### 2. 마이크로프로세서 (Microprocessor)
* CPU의 한 형태로, 하나의 칩 안에 중앙처리장치 기능이 통합된 소형화된 프로세서다.
* 일반적으로 개인용 컴퓨터나 서버 등에 사용된다.
* 예시: Intel 4004, Intel 8080, AMD Athlon.

***

### 3. 마이크로컨트롤러 (Microcontroller, MCU)
* CPU, 메모리, I/O 포트 등을 하나의 칩에 통합한 소형 컴퓨터 시스템이다.
* 주로 임베디드 시스템에 사용되며, 자동화 기기나 가전제품 등 다양한 전자 장치에 적용된다.
* 예시: Arduino Uno (ATmega328), Raspberry Pi Pico (RP2040), ESP32.

***

### 4. SoC (System on Chip)
* 여러 개의 기능을 하나의 칩에 통합한 시스템이다. 
* CPU, GPU, 메모리, 입출력 제어장치 등 다양한 컴포넌트를 하나의 칩에 담고 있다.
* 스마트폰, 태블릿 등 모바일 기기에서 많이 사용된다.
* 예시: Qualcomm Snapdragon 888, Apple A14 Bionic, Samsung Exynos 2100.

***

### 5. AP (Application Processor)
* 주로 스마트폰, 태블릿, 웨어러블 기기 등에서 애플리케이션을 처리하는 프로세서다.
* SoC의 일부로 존재할 수 있으며, 그래픽 처리, 멀티미디어 처리, 애플리케이션 실행 등을 담당한다.
* 예시: Qualcomm Snapdragon 865, Samsung Exynos 990.

***

### 6. 요약 및 정리
* CPU와 마이크로프로세서는 주로 컴퓨터 시스템에서 연산을 담당하는 중앙 처리 장치
* 마이크로컨트롤러는 작은 임베디드 시스템에서 사용
* SoC는 여러 기능을 하나의 칩에 통합한 시스템
* AP는 주로 모바일 기기에서 애플리케이션을 처리하는 프로세서

***

## 🔲ESP32 기반 개발 보드
### 1. ESP32 SoC (System on Chip)
* 설명: ESP32 칩 자체로, Wi-Fi 및 Bluetooth 기능을 갖춘 고성능 마이크로컨트롤러.
* 특징: 듀얼 코어, 저전력 설계, 다양한 인터페이스 지원(UART, SPI, I2C 등).
* 예시: ESP32-D0WDQ6, ESP32-S0WD.

![image](https://github.com/user-attachments/assets/034117dd-2eb1-4126-b3cb-cc800dca2209)

### 2. ESP32 모듈
* 설명: ESP32 SoC에 플래시 메모리, 안테나 등을 포함한 통합 모듈.
* 특징: 보드 설계가 간편하고, 인증된 RF 성능 제공.
* 예시: ESP-WROOM-32, ESP32-CAM.

![image](https://github.com/user-attachments/assets/c16eda94-35ac-4ffc-82e5-defd4822b74c)


### 3. ESP32 개발 보드
* 설명: ESP32 모듈을 기반으로 USB 인터페이스, 전원 관리 등을 추가한 완성형 보드.
* 특징: 프로토타이핑이 쉬우며, 개발환경(Arduino, ESP-IDF) 지원.
* 예시: ESP32 DevKit V1, ESP32-WROVER-KIT.

![image](https://github.com/user-attachments/assets/9c845758-1556-4f43-ad19-8b30b3e26293)


***

## 💼 IoT 및 스마트 디바이스 관련 직업
### 1. 하드웨어 및 펌웨어 엔지니어링

* IoT 디바이스의 펌웨어 개발 (C, C++, RTOS 활용)
* 센서, 마이크로컨트롤러(MCU) 프로그래밍
* 채용 사례: 삼성전자, LG전자, 현대모비스 등에서 스마트 디바이스용 임베디드 SW 개발자 채용

***

### 2. 소프트웨어 및 데이터 엔지니어링

* IoT 기기와 클라우드를 연결하는 소프트웨어 개발
* 프로토콜(MQTT, CoAP, HTTP 등) 및 API 개발
* 채용 사례: 아마존(AWS IoT 팀), 마이크로소프트(Azure IoT), KT(스마트홈 플랫폼 개발)

***

### 3. 보안 및 네트워크

* IoT 기기의 보안 취약점 분석 및 해킹 방지
* 보안 인증, 암호화 프로토콜 적용 (TLS, SSL, Blockchain IoT)
* 채용 사례: 시스코, IBM, 삼성리서치, 네트워크 엔지니어 (5G/LPWAN/LoRa 관련)


***

### 4. IoT 서비스 및 기획

* IoT 제품의 시장 조사 및 서비스 기획
* 스마트홈, 스마트팩토리, 헬스케어 등 다양한 산업에서 기획 업무 수행
* 채용 사례: 삼성전자(스마트 가전 기획), LG CNS(스마트팩토리 기획)UX/UI 디자이너 (IoT 전용 앱 개발)

***

## 🔥 IoT 직무를 위한 필요한 기술 스택

💡 하드웨어 분야
* C/C++, RTOS, 임베디드 시스템, 센서 인터페이스

💡 소프트웨어 분야
* Python, JavaScript, MQTT, REST API, 클라우드 (AWS, Azure)

💡 데이터 분석 및 AI
* 머신러닝 (TensorFlow, PyTorch), 데이터 엔지니어링

💡 보안
* 암호화, IoT 보안 프로토콜, 블록체인 IoT

***
