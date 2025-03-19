# 3주차: ESP32 GPIO 입출력 실습

## 📋개요
* ESP32 GPIO
* 옴의 법칙
* 풀업 저항과 풀다운 저항
* 디지털 출력 - LED 제어
* 아날로그 출력 (PWM) – LED 밝기 조절
* 디지털 입력 - 버튼 제어
* 실습 정리
* 추가 학습

***

## ESP32 GPIO

### 🔌 **ESP32 GPIO (General Purpose Input/Output)**  

> 다양한 기능을 수행할 수 있는 다목적 핀이다. 입력 또는 출력으로 설정할 수 있으며, PWM, ADC, I2C, SPI, UART 등 여러 기능을 지원한다.  

![image](https://github.com/user-attachments/assets/72e47fca-6433-4e44-80db-bb99b9549f12)

---

### 📌 **ESP32 GPIO 특징**  

✅ **GPIO 개수**  
- ESP32는 **총 39개의 GPIO 핀**을 제공한다.  
- 보드에 따라 사용 가능한 GPIO가 다를 수 있다.  

✅ **입출력 모드**  
- **입력(Input)**: 센서 데이터 읽기 (예: 버튼, 온도 센서)  
- **출력(Output)**: LED, 모터 등 외부 장치 제어  
- **풀업/풀다운 저항 설정 가능**  

✅ **특수 기능 지원**  
- **ADC (아날로그 입력)**: 0~3.3V 범위의 아날로그 값을 읽을 수 있다.  
- **PWM (펄스 폭 변조)**: 밝기 조절, 모터 속도 조절 등에 활용 가능.  
- **터치 센싱**: GPIO를 터치 센서로 활용 가능.  
- **I2C, SPI, UART**: 다양한 통신 프로토콜을 지원.  

✅ **사용 불가능한 핀 (⚠️ 주의!)**  
- GPIO 6~11: 내부 플래시 메모리와 연결되어 사용 불가능.  
- GPIO 34~39: **출력 불가**, 입력 전용.  
- 일부 GPIO는 부팅 모드에 영향을 줄 수 있어 주의가 필요하다.  

---

### 🎯 **ESP32 GPIO 예제 코드 (LED 깜빡이기)**  
```cpp
#define LED_PIN 2  // 내장 LED 핀

void setup() {
  pinMode(LED_PIN, OUTPUT);  // GPIO 2를 출력 모드로 설정
}

void loop() {
  digitalWrite(LED_PIN, HIGH); // LED 켜기
  delay(1000);                 // 1초 대기
  digitalWrite(LED_PIN, LOW);  // LED 끄기
  delay(1000);                 // 1초 대기
}
```

---

### 🔍 **정리**  
ESP32의 GPIO는 **다양한 입력 및 출력 기능**을 지원하며, 센서 입력, LED 제어, 통신 인터페이스 등 다양한 용도로 활용할 수 있다. 하지만 일부 GPIO 핀은 사용이 제한되므로 핀 맵을 참고하여 적절한 핀을 선택해야 한다. 🚀

***

## 옴의 법칙
> 옴의 법칙(Ohm’s Law)은 전기의 기본 원리 중 하나로, 전압(Voltage), 전류(Current), 저항(Resistance) 사이의 관계를 나타내는 법칙이다.
* https://github.com/movie-01/SmartDevice/wiki/3%EC%A3%BC%EC%B0%A8_%EC%B0%B8%EA%B3%A0-%E2%80%90-%EC%98%B4%EC%9D%98-%EB%B2%95%EC%B9%99(Ohm's-Law)

***

## 풀업 저항과 풀다운 저항
> 풀업 저항은 신호를 기본적으로 높은 전압(논리 HIGH)으로 유지하기 위해 사용되는 저항이고, 풀다운 저항은 신호를 기본적으로 낮은 전압(논리 LOW)으로 유지하기 위해 사용되는 저항이다.
* https://github.com/movie-01/SmartDevice/wiki/3%EC%A3%BC%EC%B0%A8_%EC%B0%B8%EA%B3%A0-%E2%80%90-%ED%92%80%EC%97%85-%EC%A0%80%ED%95%AD(Pull%E2%80%90up-Resistor)%EA%B3%BC-%ED%92%80%EB%8B%A4%EC%9A%B4-%EC%A0%80%ED%95%AD(Pull%E2%80%90down-Resistor)

## 디지털 출력 - LED 제어
![image](https://github.com/user-attachments/assets/23ec0144-429c-4539-ae05-f861cf530a5d)

![image](https://github.com/user-attachments/assets/90a262d2-6ccb-44fd-9e7d-d3555945d375)
```cpp
#define LED_PIN 4

void setup() {
  pinMode(LED_PIN, OUTPUT); // LED 핀을 출력으로 설정
}

void loop() {
  digitalWrite(LED_PIN, HIGH); // LED 켜기
  delay(1000); // 1초 대기
  digitalWrite(LED_PIN, LOW); // LED 끄기
  delay(1000); // 1초 대기
}
```


https://github.com/user-attachments/assets/70afed8f-4453-4132-883b-ee133d5ab240


***

## 아날로그 출력(PWM) – LED 밝기 조절
![image](https://github.com/user-attachments/assets/5690274d-40b8-4bc2-9ef6-e6e1042fbcdb)
```cpp
#define LED_PIN 4  // LED가 연결된 핀 번호

void setup() {
  pinMode(LED_PIN, OUTPUT); // LED 핀을 출력 모드로 설정
}

void loop() {
  // LED 밝기를 점점 증가 (0 -> 255)
  for (int brightness = 0; brightness <= 255; brightness++) { 
    analogWrite(LED_PIN, brightness); // LED 밝기 설정 (PWM)
    delay(10); // 10ms 대기 (부드럽게 밝아지도록)
  }
  
  // LED 밝기를 점점 감소 (255 -> 0)
  for (int brightness = 255; brightness >= 0; brightness--) { 
    analogWrite(LED_PIN, brightness); // LED 밝기 설정 (PWM)
    delay(10); // 10ms 대기 (부드럽게 어두워지도록)
  }
}

```


https://github.com/user-attachments/assets/1764c8c4-17ea-4206-8ca7-d912be327062


***

## 디지털 입력 - 버튼 제어
![image](https://github.com/user-attachments/assets/1116cc60-348c-467d-9139-934c603ef000)
```cpp
#define LED_PIN 4      // LED가 연결된 핀 번호
#define BUTTON_PIN 33  // 버튼이 연결된 핀 번호

void setup() {
  pinMode(LED_PIN, OUTPUT);   // LED 핀을 출력 모드로 설정
  pinMode(BUTTON_PIN, INPUT); // 버튼 핀을 입력 모드로 설정
}

void loop() {
  if (digitalRead(BUTTON_PIN) == HIGH) { // 버튼이 눌렸는지 확인 (HIGH면 눌림)
    digitalWrite(LED_PIN, HIGH); // LED 켜기
  } else { 
    digitalWrite(LED_PIN, LOW);  // LED 끄기
  }
}
```

https://github.com/user-attachments/assets/3e2752f4-3c94-41f3-8300-da1f0d077d9e


***

## 학습 정리

* 디지털 출력: LED 켜고 끄기
* 아날로그 출력: PWM을 이용한 LED 밝기 조절
* 디지털 입력: 버튼을 이용한 LED 제어

***

## 추가 학습

```cpp
#define LED_PIN 4
#define BUTTON_PIN 33

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP); // 내부 풀업 저항 사용
}

void loop() {
  if (digitalRead(BUTTON_PIN) == LOW) { // 버튼을 누르면 LOW 상태
    digitalWrite(LED_PIN, HIGH); // LED 켜짐
  } else {
    digitalWrite(LED_PIN, LOW); // 버튼을 누르지 않으면 LED 꺼짐
  }
}
```
https://github.com/user-attachments/assets/c9ec8a99-bd2e-4e91-ad9b-b5490a997e6d