# 2주차: Arduino IDE 및 ESP32 개발환경 설정

## 📋개요
* Arduino IDE 2.0 소개(IDE란?, Arduino IDE란?, Arduino IDE 2.0의 특징)
* 개발환경 세팅하기(Arduino IDE 설치)
* ESP32 개발환경 설정하기
* ESP32 기본 예제 실행 - Blink 프로그램
* Blink 예제 코드 분석
* 추가 실습 - LED 점멸 속도 조절
* 학습 정리

***

## 💻 Arduino IDE 2.0 소개
   - **IDE란?**: 코드 작성 및 실행을 위한 소프트웨어 도구  
   - **Arduino IDE란?**: Arduino 보드와 연동하여 프로그래밍할 수 있는 환경  
   - **Arduino IDE 2.0의 특징**: 향상된 사용자 인터페이스, 빠른 코드 작성, 디버깅 기능

***

## ⚙️ **개발환경 세팅하기**   
   - **Arduino IDE 설치**: 공식 웹사이트에서 IDE 다운로드 후 설치
구글에 아두이노 다운로드 2주차: Arduino IDE 및 ESP32 개발환경 설정

## 📋개요
* Arduino IDE 2.0 소개(IDE란?, Arduino IDE란?, Arduino IDE 2.0의 특징)
* 개발환경 세팅하기(Arduino IDE 설치)
* ESP32 개발환경 설정하기
* ESP32 기본 예제 실행 - Blink 프로그램
* Blink 예제 코드 분석
* 추가 실습 - LED 점멸 속도 조절
* 학습 정리

***

## 💻 Arduino IDE 2.0 소개
   - **IDE란?**: 코드 작성 및 실행을 위한 소프트웨어 도구  
   - **Arduino IDE란?**: Arduino 보드와 연동하여 프로그래밍할 수 있는 환경  
   - **Arduino IDE 2.0의 특징**: 향상된 사용자 인터페이스, 빠른 코드 작성, 디버깅 기능

***

## ⚙️ **개발환경 세팅하기**   
   - **Arduino IDE 설치**: 공식 웹사이트에서 IDE 다운로드 후 설치
* 구글 검색창에 "아두이노 다운로드"를 검색하거나
* https://www.arduino.cc/en/software << URL 통해 홈페이지 들어가기.

<img src="https://github.com/user-attachments/assets/20a4bea2-0c38-432d-b3b2-80910f3f157e" width="440" height="200"/>
<img src=https://github.com/user-attachments/assets/04fad5de-b033-48fc-988b-a363b774577c width="440" height="200"/>
<img src=https://github.com/user-attachments/assets/536bad08-67da-45ae-bbfc-2da0224837d8 width="440" height="200"/>
<img src=https://github.com/user-attachments/assets/0bf06be3-4a97-4b5d-afbc-2432f483ca2e width="440" height="200"/>

***

> 설치 중에는 따로 설정할 내용 없이 다음 버튼 계속 클릭하면 된다.

<img src=https://github.com/user-attachments/assets/f2c2ec60-aaaa-41a4-a9b7-fda8efd120a6 width="100%" height="400"/>

***

## 🔧 **ESP32 개발환경 설정하기**   
   - ESP32 보드를 설정하고, IDE에 보드 추가

> 1. 파일 > 환경 설정
> 2. 추가적인 보드 매니저 URL
> 3. "https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json" 입력
> 4. "확인" 클릭
<img src=https://github.com/user-attachments/assets/df8c4be6-be08-40fa-ae14-10f175b91efe width="100%" height="500"/>

***

> 1. 사이드 탭에서 보드 매니저 선택
> 2. "esp32" 검색
> 3. 설치
<img src=https://github.com/user-attachments/assets/f302f7f3-1fd7-4d9d-a1b6-20a172f75b1d width="100%" height="500"/>

***
> 1. https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads << URL 클릭 후, DOWNLOADS 클릭
> 2. "CP210x Universal Windows Driver" 클릭해서 다운로드
![image](https://github.com/user-attachments/assets/ea66e545-9892-43f8-a0eb-fb1a46b8cd61)

***

> 1. 단축키 "Win + X" 입력 후, 장치 관리자 클릭
> 2. 포트 항목 찾고 ">" 클릭하여 펼쳐서 나온 항목 우클릭
> 3. "드라이버 업데이트" 클릭
![image](https://github.com/user-attachments/assets/44d34d66-b583-4a70-8ff6-daab47a5ca1c)

***

> 1. "내 컴퓨터에서 드라이버 찾아보기" 클릭
> 2. "찾아보기" 클릭
> 3. "CP210x_Universal_Windows_Driver" 클릭
> 4. "확인" 클릭
> 5. "다음" 클릭
![image](https://github.com/user-attachments/assets/634e4afd-9b58-4240-9e5a-1d4e30906b49)


***

> 1. "보드 선택" 클릭
> 2. "보드 및 포트를 선택하세요." 클릭
> 3. 'doit' 입력
> 4. DOIT ESP32 DEVKIT V1 선택 및 장치관리자에서 CP210x포트 찾기
> 5. "확인" 클릭
<img src=https://github.com/user-attachments/assets/768ea30f-ad12-432c-89cd-3105a951edb0 width="100%" height="500"/>

***

## 🖲️ **ESP32 기본 예제 실행 - Blink 프로그램**   
   - LED가 깜빡이는 기본 예제 코드 실행
> 1. "파일" 클릭
> 2. "예제" 클릭
> 3. "01.Basics" 클릭
> 4. "Blink" 클릭
> 5. "DOIT ESP32 DEVKIT V1" 클릭
> 6. 실행
<img src=https://github.com/user-attachments/assets/989b2830-7afe-4196-8b11-0aeef825f477 width="600" height="400"/>

https://github.com/user-attachments/assets/281ff20b-b89a-40a2-871b-8c92a04567e6

***

## 🔍 **Blink 예제 코드 분석**   
   - 코드 내 동작 원리와 함수 분석 (digitalWrite, delay 등)

> 
<img src=https://github.com/user-attachments/assets/53a2cad6-2215-401b-bfc2-248a0313e091 width="500" height="500"/>


```ruby
void setup() {                     # 이름 그대로 실행 시에 한 번 실행되는 코드다.
  pinMode(LED_BUILTIN, OUTPUT);    # pinMode 함수를 선언한 것이다.
}

void loop() {                      # 무한반복되는 코드다.
  digitalWrite(LED_BUILTIN, HIGH); # LED 켜기
  delay(1000);                     # 1000ms(= 1초) 기다리기
  digitalWrite(LED_BUILTIN, LOW);  # LED 끄기
  delay(1000);                     # 1000ms(= 1초) 기다리기
}
```

***

## ⏱️ **추가 실습 - LED 점멸 속도 조절**   
   - `delay()` 값 변경으로 점멸 속도 조정
🔹 실습 방법
* 기존 Blink 코드에서 delay(1000); 값을 delay(500);으로 변경
* 업로드 후 LED 점멸 속도가 빨라지는지 확인
* delay(2000);으로 변경하여 점멸 속도가 느려지는지 확인
🔹 실습 코드 예시

```ruby
void setup() {                     # 이름 그대로 실행 시에 한 번 실행되는 코드다.
  pinMode(LED_BUILTIN, OUTPUT);    # pinMode 함수를 선언한 것이다.
}

void loop() {                      # 무한반복되는 코드다.
  digitalWrite(LED_BUILTIN, HIGH); # LED 켜기
  delay(500);                      # 500ms(= 0.5) 기다리기
  digitalWrite(LED_BUILTIN, LOW);  # LED 끄기
  delay(2000);                     # 2000ms(= 2초) 기다리기
}
```

***

## 📚 **학습 정리**
   - 실습 내용 요약 및 이해한 개념 정리

| 학습 내용 | 요약 |
| --- | --- |
| `Arduino IDE 2.0 소개` | 코드 작성 및 실행을 위한 소프트웨어 도구 |
| `개발환경 세팅` | Arduino IDE 설치: 공식 웹사이트에서 IDE 다운로드 후 설치 |
| `ESP32 개발환경 설정` | ESP32 보드를 설정하고, IDE에 보드 추가 |
| `ESP32 기본 예제 실행` | LED가 깜빡이는 기본 예제 코드 실행|
| `Blink 예제 코드 분석` | 코드 내 동작 원리와 함수 분석 (digitalWrite, delay 등) |
| `LED 점멸 속도 조절` | delay() 값 변경으로 점멸 속도 조정 |

***
