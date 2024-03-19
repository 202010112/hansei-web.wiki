# 목차
### 1. 아두이노 설치
### 2. 기본 세팅
### 3. 내부 LED 점멸 실습


## 아두이노 설치
1. 아두이노는 해당 사이트에서 설치합니다.

https://www.arduino.cc/en/software
![image](https://github.com/202010112/hansei-web/assets/117960031/b4700af1-c133-4a16-a1bf-017472060061)

2. 아래 링크의 접속하여 cp2102 드라이브를 설치합니다.
https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers

3. 아두이노를 켠 뒤, 추가 보드 관리자에 해당 URL을 넣어줍니다.
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_dev_index.json
![image](https://github.com/202010112/hansei-web/assets/117960031/11735971-4d76-49a7-b017-eb065771b0e4)

## 기본 세팅

1. 보드매니저에서 ESP32를 검색하고 install 합니다.
![image](https://github.com/202010112/hansei-web/assets/117960031/bb1a48ed-5f3d-49d9-a90c-987dacb42d58)

2. 컴퓨터와 ESP32를 연결합니다.

3. 보드 선택에서 ESP32를 선택합니다.

![image](https://github.com/202010112/hansei-web/assets/117960031/26b9f4dc-f0d3-4265-8277-bffe728775aa)

4. 완료!

## 내부 LED 점멸 실습

1. 사용할 코드는 아래와 같습니다.

`int LED_BUILTIN = 2; 

void setup() { 

pinMode(LED_BUILTIN, OUTPUT);


}

void loop() { 

delay(1000); 

digitalWrite(LED_BUILTIN, LOW);   

delay(1000);

}`


2. -> 버튼을 누르면 정상 작동됩니다.

![image](https://github.com/202010112/hansei-web/assets/117960031/beff72c0-e269-4790-b759-3e4613bb74ea)




https://github.com/202010112/hansei-web/assets/117960031/2011fb46-eaae-4475-9c86-676e3b855b85

