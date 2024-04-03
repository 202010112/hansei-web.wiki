# 목차


***
### Server
>  정의

> 종류


### IDC

> 정의


### SSID

>정의

### DHCP 프로토콜

>정

### 실습
> 간단한 웹 서버 제작

> LED 제어 웹 서버

> BLE 방식 데이터 송수신


***


## Server

### 정의

### 종류


## IDC

### 정의



## DHCP 프로토콜
ESP32와 연결되면 DHC 프로토콜이 보내진다.


## 실습

### 간단한 웹 서버 제작

1. 노트북과 ESP32-dekit를 연결한다.

2. 노트북을 Wi-Fi에 연결 후 아래 코드를 실행한다.

<details>
    <summary>자세히</summary>

<!-- summary 아래 한칸 공백 두고 내용 삽입 -->

```
#include <WiFi.h>        // WiFi 라이브러리를 포함합니다.
#include <WebServer.h>   // WebServer 라이브러리를 포함합니다.

const char* ssid = "YourWiFiSSID";             // 연결할 Wi-Fi의 SSID를 입력합니다.
const char* password = "YourWiFiPassword";     // Wi-Fi의 비밀번호를 입력합니다.

WebServer server(80);                          // 포트 번호 80을 사용하여 WebServer 객체를 생성합니다.

void handleRoot() {
  server.send(200, "text/plain", "Hello from ESP32!");   // "/" 경로에 대한 요청을 처리하는 핸들러 함수입니다.
}

void setup() {
  Serial.begin(115200);                         // 시리얼 통신을 초기화합니다.

  WiFi.begin(ssid, password);                    // Wi-Fi에 연결합니다.
  Serial.println("Connected to WiFi");           
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }

  server.on("/", handleRoot);                    // "/" 경로에 대한 요청을 handleRoot() 함수로 처리합니다.

  while (WiFi.status() != WL_CONNECTED) {        // Wi-Fi 연결이 완료될 때까지 대기합니다.
      delay(500);
      Serial.print(".");
  }

  Serial.println("");
  Serial.println("WiFi connected.");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());                // Wi-Fi의 로컬 IP 주소를 출력합니다.

  server.begin();                                // 서버를 시작합니다.
}

void loop() {
  server.handleClient();                         // 클라이언트의 요청을 처리합니다.
}

```
</details>


3. 시리얼 모니터에 나온 IP를 인터넷 창에 입력한다.

![image](https://github.com/202010112/hansei-web/assets/117960031/279842fd-992a-4244-ad1e-9b208243ba8e)


4. 연결을 확인한다.

![image](https://github.com/202010112/hansei-web/assets/117960031/7ead1d88-19b2-47ba-8fba-8ce7022cd6c5)




### 문제


1. 아래 이미지처럼 시리얼 모니터에 IP가 출력되지 않는 문제가 생겼다.


![image](https://github.com/202010112/hansei-web/assets/117960031/449395bd-83ea-4461-93c8-6e065ee11c96)



> 해결

코드의 출력 속도와 시리얼 모니터의 출력 속도가 달라 생긴 일이었다.
아래 이미지처럼 출력 속도를 같게 만드니 해결되었다.

![111](https://github.com/202010112/hansei-web/assets/117960031/d5df5b4c-c1b3-4075-b68f-55645591d3ca)



2. IP 주소를 입력해도 페이지가 뜨지 않았다.

![image](https://github.com/202010112/hansei-web/assets/117960031/00ff7935-d105-4ac3-8c17-101abb1f825e)


> 해결

노트북과 ESP32가 같은 Wi-Fi를 사용하지 않아 일어난 일이었다.
같은 Wi-Fi를 사용하니 무사히 연결되었다.


### LED 제어 웹 서버

<details>
    <summary>자세히</summary>

<!-- summary 아래 한칸 공백 두고 내용 삽입 -->

</details>

