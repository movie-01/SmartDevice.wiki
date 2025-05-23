# 11주차 - Arduino Cloud Reports

***

## 개요
* Arduino Cloud
* 실습

***

# 🛰 Arduino Cloud

**Arduino Cloud**는 Arduino 플랫폼에서 제공하는 공식 클라우드 서비스로, IoT(Internet of Things) 기기들을 웹을 통해 원격으로 모니터링하고 제어할 수 있도록 설계되었습니다. **웹 기반 대시보드**, **자동 장치 동기화**, **클라우드 변수**, **OTA 업데이트** 등의 기능을 지원하며, 초보자부터 전문가까지 모두 쉽게 활용할 수 있습니다.

---

## 🔧 주요 구성 요소

| 구성 요소                 | 설명                                                              |
| --------------------- | --------------------------------------------------------------- |
| **Things**            | 하나의 물리적인 장치를 정의하는 단위. 각 Thing에는 장치(Device), 네트워크 설정, 변수 등이 포함됨. |
| **Devices**           | 실제 하드웨어(예: Arduino MKR WiFi 1010 등)로, Arduino Cloud와 연동됨.       |
| **Variables**         | 클라우드에 정의된 변수로, 장치와 클라우드 간 실시간 데이터 송수신에 사용됨.                     |
| **Dashboards**        | 웹 UI에서 시각적으로 데이터를 표시하거나 제어할 수 있는 구성 요소. 다양한 위젯(게이지, 스위치 등) 제공.  |
| **Sketches**          | Arduino 기기에 업로드되는 코드. 클라우드에서 자동 생성하거나 수정 가능.                    |
| **OTA(Over-the-Air)** | 무선으로 펌웨어 업데이트를 수행하는 기능. 원격 유지보수에 유리함.                           |

---

## 🌐 주요 기능

* **실시간 데이터 송수신**
  클라우드 변수로 센서 데이터를 실시간으로 모니터링하고 액추에이터를 제어 가능.

* **웹 기반 대시보드**
  다양한 위젯을 통해 센서 값 시각화 및 장치 제어 UI 생성 가능.

* **스마트폰 앱 연동**
  Arduino IoT Remote 앱(Android/iOS)으로 모바일에서 제어 가능.

* **IFTTT/Webhooks 연동**
  자동화된 워크플로우를 구축하거나 외부 서비스와 연동 가능.

* **멀티 플랫폼 지원**
  Linux/Windows/macOS 환경과 호환되며, 브라우저 기반으로 개발 가능.

---

## 🔌 지원하는 하드웨어

| 보드 이름                 | 클라우드 호환 여부                        |
| --------------------- | --------------------------------- |
| Arduino MKR WiFi 1010 | ✅                                 |
| Arduino Nano 33 IoT   | ✅                                 |
| Arduino Uno R4 WiFi   | ✅                                 |
| ESP32/ESP8266         | ✅ *(IoT Cloud Compatible로 등록 필요)* |
| Arduino Portenta H7   | ✅                                 |

---

## 💡 사용 예시

### 1. 스마트 온습도 모니터

* **센서**: DHT11
* **보드**: Arduino Nano 33 IoT
* **기능**: 실시간 온습도 측정 → [Arduino Cloud](https://cloud.arduino.cc/) 대시보드 표시

### 2. 원격 조명 제어

* **보드**: MKR WiFi 1010
* **기능**: 웹 대시보드에서 버튼 클릭 → 릴레이 제어로 조명 ON/OFF

### 3. 실내 공기질 모니터링

* **센서**: MQ-135
* **기능**: CO2 수치 감지 → 기준 이상일 경우 경고 알림 발송(IFTTT)

***

## 실습
1.[Arduino Cloud Page](https://cloud.arduino.cc/)에 접속하여 회원가입 및 로그인
2.Thing tab에서“CREATE THING” 버튼을 클릭한다.

![image](https://github.com/user-attachments/assets/36cf5a16-389a-40f7-872d-846e6569899b)

***

3.ADD 버튼을 눌러 아래 사진과 같이 생성 후 ADD VARIABLE 클릭한다.

![image](https://github.com/user-attachments/assets/c6799379-90dd-4de6-a5f4-4f8ef8e008f2)
![image](https://github.com/user-attachments/assets/d98b0678-e5f1-4274-b12b-914c7e7306ec)

***

4. "Associated Device" 아래 사슬 버튼 클릭

![image](https://github.com/user-attachments/assets/8faaacbf-795f-463e-b36a-067b75d4f4d1)

***

5. 아래 사진을 참고하여 계속 진행한다.

![image](https://github.com/user-attachments/assets/3243aeb0-b219-41d6-9940-b0e76fdfa902)
![image](https://github.com/user-attachments/assets/52e87d88-1af7-4333-9590-b8f1f05567a8)
![image](https://github.com/user-attachments/assets/3e4445c5-cfbe-4168-a019-7b002b245541)

***

6. "Device ID"와 "Secret Key"의 값을 메모해둔다.

![image](https://github.com/user-attachments/assets/65ebe45e-617c-4859-9e0b-8aa870e59b5a)

***

7. 계속 진행하여 확인 버튼 누른 후, "Network" 아래 사슬 버튼 클릭

![image](https://github.com/user-attachments/assets/1952b8ba-c588-4d2c-aafb-ae149515d68c)

***

8. 네트워크 이름과 네트워크 암호 및 “Security Key”의 값을 입력한다.

9. "Sketch" 탭에서 자동으로 생성된 스케치 파일을 볼 수 있다.

***

## 코드 실습

```cpp
#include "thingProperties.h"
#include "DHT.h"

int led_pin = 23;
int dh11_pin = 13;

DHT dht(dh11_pin, DHT11);

void setup() {
  pinMode(led_pin, OUTPUT);
  dht.begin();
  // Initialize serial and wait for port to open:
  Serial.begin(9600);
  // This delay gives the chance to wait for a Serial Monitor without blocking if none is found
  delay(1500);

  // Defined in thingProperties.h
  initProperties();

  // Connect to Arduino IoT Cloud
  ArduinoCloud.begin(ArduinoIoTPreferredConnection);

  /*
     The following function allows you to obtain more information
     related to the state of network and IoT Cloud connection and errors
     the higher number the more granular information you’ll get.
     The default is 0 (only errors).
     Maximum is 4
  */
  setDebugMessageLevel(2);
  ArduinoCloud.printDebugInfo();
}

void loop() {
  ArduinoCloud.update();
  // Your code here
  // Read temperature as Celsius (the default)
  temperature = dht.readTemperature();

  // Check if any reads failed and exit early (to try again).
  if (isnan(temperature)) {
    Serial.println(F("Failed to read from DHT sensor!"));
    return;
  }
  
  Serial.print(F("Temperature: "));
  Serial.println(temperature);
  
  delay(1000);
}

/*
  Since LedState is READ_WRITE variable, onLedStateChange() is
  executed every time a new value is received from IoT Cloud.
*/
void onLedStateChange()  {
  // Add your code here to act upon LedState change
  Serial.print("LED state is changed : ");
  Serial.println(led_state);
  if (led_state) {
    digitalWrite(led_pin, HIGH);
  }
  else {
    digitalWrite(led_pin, LOW);
  }
}
```

***

## 참고
> 실습 진행하면서 USB 오류가 발생하기도 한다. 이때 본인 컴퓨터의 맞는 버전을 다운 받고 크롬을 활용해야 된다. 네이버 웨일을 사용하면 실행이 안 되는 오류가 있다.

***

## 결과

https://github.com/user-attachments/assets/7934b4b8-523f-45a7-9eba-d2455db0d20b