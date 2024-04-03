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
IDC는 ‘인터넷 데이터 센터’(Internet Data Center)의 준말로, 인터넷(Internet) 연결의 핵심이 되는 서버(Server)를 한 데 모아 집중시킬 필요가 있을 때 설립하는 시설을 말합니다. 


데이터 센터는 서버 컴퓨터와 네트워크 회선 등을 제공하는 건물이나 시설을 말합니다. 즉, 디지털 데이터를 저장 및 관리하고 IT 인프라를 보관하는 물리적 건물 또는 시설입니. 서버 호텔(server hotel)이라고도 부릅다. 데이터 센터는 인터넷의 보급과 함께 폭발적으로 성장하기 시작했습니다. 인터넷 검색, 쇼핑, 게임, 교육 등 방대한 정보를 저장하고 웹 사이트에 표시하기 위해 수천, 수만 대의 서버 컴퓨터가 필요하게 되자, 이 서버 컴퓨터를 한 장소에 모아 안정적으로 관리하기 위한 목적으로 인터넷 데이터 센터를 건립하게 되었습니다. 통신업체의 데이터 센터는 인터넷 데이터 센터(Internet data center, IDC), 클라우드 서비스를 위한 데이터 센터는 클라우드 데이터 센터(cloud data center)로 부르기도 하나, 요즘 이러한 용어들의 구분은 거의 사라지고 데이터 센터라는 용어 하나로 통합되어 쓰이고 있습니다.


데이터 센터는 매일 중단 없는 서비스를 제공하기 위해, 안정적인 전력 공급과 인터넷 연결 및 보안이 중요합니다. 인터넷 데이터 센터는 주로 여러 층으로 된 고층 빌딩에 설치하며, 각 층마다 사용자 그룹별로 케이지(cage)를 설치하고 그 안에 여러 개의 랙(rack)을 설치한 뒤, 각 랙마다 스위치(switch)를 두고 여러 대의 서버 컴퓨터(server computer)를 연결하는 구조로 되어 있습니다. 또한 서버 컴퓨터에서 방출하는 열기를 식히기 위한 대용량 냉각 장치 등 일정한 온도와 습도를 유지하기 위한 항온 항습 장치를 설치하여 운영하고 있습니다.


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

