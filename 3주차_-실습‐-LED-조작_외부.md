# 목차


***
### ESP32 DEVKIT 
>  ESP32 DEVKIT 

> DAC와 PWM의 차이

> PWM 추가 조사

### 실습
> LED 점멸

> LED 점멸_아날로그

> LED 점멸_버튼

> LED 점멸_가변저항모듈


***

## ESP32 DEVKIT 

### ESP32 DEVKIT 


![image](https://github.com/202010112/hansei-web/assets/117960031/be6f31a7-4ccf-4257-8568-b3a618a0fb68)

위 사진은 ESP32 DEVKIT의 간단한 구조입니다. 
ESP32 DEVKIT은 EN, VIN, 3V3, GND핀 및 입력 전용핀(34, 35, 36, 39) 제외한 모든 핀을 디지털 출력으로 사용할 수 있습니다.

ESP32는 10개의 정전식 터치 입력 센서를 가지고 있고, 이 센서는 사람의 피부 같이 전하를 가진 것들의 전하 변화를 측정할 수 있습니다. 해당 터치 센서는 GPIO(4, 0, 2, 15, 12, 13, 14,27, 33, 32)에 연결되어 있습니다.

또한 ESP는 18개의 12-bit ADC 채널을 가지고 있고, 다음의 GPIO 는 각각 해당 ADC 채널로 사용될 수 있습니다.
GPIO (36, 37, 38, 39, 32, 33, 34, 35, 4, 0, 2, 15, 13, 12, 14, 27, 25, 26) 

ADC 입력 채널은 12-bit 해상도를 가지고 있으므로, 아날로그 값을 읽으면 0~4095 사이의 값을 얻을 수 있습니다. 여기서 0은 0V, 4095는 3.3V를 의미합니다. 또한 코드에서 각 채널의 해상도나 ADC 범위를 조정할 수 있습니다. ESP32 ADC 핀은 리니어 한 속성을 가지고 있지 않으므로 주의해야 합니다. 0V와 0.1V, 또는 3.2V와 3.3V를 거의 구별하지 못하므로 ADC를 사용할 때 이 점을 염두에 두어야만 합니다.



### DAC와 PWM의 차이

![image](https://github.com/202010112/hansei-web/assets/117960031/5a414e43-a33e-4453-877e-7ec9f0eaccbf)

DAC는 PWM과 다르게 아날로그 신호를 직접 출력합니다.

입력 기준 전압(별도 설정 없는 경우 우노에서는 5V 전원 전압)을 DAC의 분해능으로 나누어 출력해 줍니다.

12bit DAC는 5V를 4096단계로 나누어 약 1.22mV 단위로 전압을 변경해 줄 수 있습니다.

PWM는 5V 디지털 신호를 매우 빠르게 ON-OFF 하여 주파수를 만들면서 주파수의 High/Low 비율(듀티비)를 조절하여 평균 전압을 변경하는 기능입니다.

실제 전압은 5V(HIGH)와 0V(LOW)의 디지털 신호이며, 약 490Hz의 속도(1초에 490번)로 ON-OFF를 반복하게 됩니다. 



![image](https://github.com/202010112/hansei-web/assets/117960031/6de4c0c7-bf60-4592-a525-04135ffe0963)

위 그림은 아날로그와 디지털 신호의 차이입니다. 


### PWM 추가 조사
펄스 폭 변조 (PWM) 또는 펄스 지속 변조 (PDM)는 아날로그 값을 펄스 신호로 인코딩하는 데 사용되는 변조 기술입니다. 모터와 같은 전기 장치에 공급되는 전원을 제어 하는 경우에도 일반적으로 사용할 수 있습니다. 전원과 부하 사이의 스위치를 빠른 속도로 켜고 끄면 부하에 공급되는 전압 및 전류의 평균 값을 제어할 수 있습니다. 오프 기간에 비해 온 기간이 길수록 부하에 공급되는 전압 및 전류가 높아집니다.

PWM은 신호의 비율을 표시하는 데에 Duty Cycle(듀티 사이클)을 사용합니다. 듀티 사이클이라는 용어는 일정한 간격 또는 '기간'에 대한 '켜짐'시간의 비율을 나타냅니다. 낮은 듀티 사이클은 대부분의 시간 동안 전원이 꺼져 있기 때문에 저전력에 해당합니다. 일반적으로 듀티 사이클은 백분율로 표시하며, 100 %가 된다면 스위치가 완전히 켜져있는 경우를 의미합니다. PWM 파형의 듀티 사이클에 따라 그림에 표시된 것처럼 평균값을 갖게 됩니다.

![image](https://github.com/202010112/hansei-web/assets/117960031/2b6b689c-c1c8-4de9-86a8-f02e0290051b)


## 실습

### LED 점멸

![KakaoTalk_20240326_185709704_01](https://github.com/202010112/hansei-web/assets/117960031/f2a41633-49ed-454c-89a5-b120481b8215)

해당 사진이 키트에 들어있는 구성품입니다. 이번 실습에서는 LED, 스위치, 가변 저항기를 사용할 예정입니다.


![KakaoTalk_20240326_185709704](https://github.com/202010112/hansei-web/assets/117960031/11624401-f55f-44cd-b192-664a5f7382b0)

![image](https://github.com/202010112/hansei-web/assets/117960031/1636f7b8-f793-4504-bbd7-35c517e7e82b)


회로를 사진처럼 연결해줍니다. 확인이 어려울 경우 아래 있는 그림을 참고해주시면 됩니다. 

이후 아래 있는 코드를 입력해줍니다.

``` 
const int ledPin = 4;
void setup(){
    pinMode(ledPin,OUTPUT);
}

void loop(){
    digitalWrite(ledPin, HIGH);
    delay(1000);
    digitalWrite(ledPin,LOW);
    delay(1000);
}
```



이후 실행을 누르면 LED가 깜빡이는 것을 볼 수 있습니다. 



https://github.com/202010112/hansei-web/assets/117960031/f06ceafa-fb1a-4974-93d1-ff219b8c757c


### LED 점멸_아날로그
이번에는 LED가 서서히 밝아지고 줄어드는 코드를 짜봅시다.
회로는 위와 동일하게 연결한 뒤, 아래 코드를 입력해줍니다.

```const int ledPin = 4 ;
void setup() {
  pinMode(ledPin,OUTPUT);
}

void loop() {
  for (int i = 0; i<=255; i++){
    analogWrite(ledPin, i);
    delay(15);
  }

  for (int i= 255; i>=0 ; i--) {
    analogWrite(ledPin,i);
    delay(15);
  }
}
```

이후 출력하면 아래 영상처럼 나옵니다.

https://github.com/202010112/hansei-web/assets/117960031/1416da6a-5d0f-4159-a8ea-7cee7027d1a5

+ 여기서 LED가 무한 반복하는 것이 싫다면, void loop() 맨 아래쪽에 while(true);을 넣어주면 됩니다.


### LED 점멸_버튼

이번에는 버튼을 누를 때마다 LED가 꺼졌다 켜지는 실습을 해봅시다. 

스위치는 그림처럼 연결해주세요. 

![image](https://github.com/202010112/hansei-web/assets/117960031/dc65de95-77de-4d43-b2cb-6bc366f3a7e5)


이후 아래 코드를 입력합니다.

```
const int buttonPin = 33; 
const int ledPin = 4; 
int buttonState = 0; 

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

void loop() {
  buttonState = digitalRead(buttonPin);
  if(buttonState == LOW) {
    digitalWrite(ledPin, HIGH);
  } else {
    digitalWrite(ledPin, LOW);
  }                  
}
```



그럼 아래 영상처럼 출력됩니다.



https://github.com/202010112/hansei-web/assets/117960031/024e987a-27d8-4adb-afba-f1cc62e51987



### LED 점멸_가변저항모듈

마지막은 가변저항모듈입니다.
연결은 아래 그림처럼 합니다.

![image](https://github.com/202010112/hansei-web/assets/117960031/4d3128a4-bdc1-4591-ba29-6b7572d5f9d2)


코드는 아래와 같습니다.

```
const int potPin = 34;
const int ledPin= 4;
int potValue = 0;

void setup() {
  pinMode (potPin, INPUT);
  pinMode (ledPin,OUTPUT);
}

void loop() {
  potValue = analogRead(potPin);
  analogWrite(ledPin, map(potValue,0,4095,0,255));
  delay(500);
} 
```

출력 시 결과입니다.

https://github.com/202010112/hansei-web/assets/117960031/088a92ba-43ef-4d08-846a-05a6b7fabf66



