# 11주차 - Arduino Cloud Reports

***

## 개요
* Arduino Cloud
* 실습

***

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

