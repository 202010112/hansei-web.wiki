# 목차

https://youtu.be/nCs6IJJbuuI?si=w-DdXV40qy5r5sBV
이것도 요약해서 넣기 


***
### Server
>  정의

> 운영체제

> 종류


### IDC

> 정의


### SSID

>정의

### DHCP 프로토콜

>정의

### 실습
> 간단한 웹 서버 제작

> LED 제어 웹 서버

> BLE 방식 데이터 송수신


***


## Server

### 정의


서버는 클라이언트에게 네트워크를 통해 정보나 서비스를 제공하는 컴퓨터 시스템으로 컴퓨터 프로그램(server program) 또는 장치(device)를 의미합니다. 특히, 서버에서 동작하는 소프트웨어를 서버 소프트웨어(server software)라고 합니다. 주로 리눅스 등의 운영 체제를 설치한 대형 컴퓨터를 사용하지만, 그렇지 않은 경우도 있습니다.

서버는 프린터 제어나 파일 관리 등 네트워크 전체를 감시·제어하거나, 메인프레임이나 공중망을 통한 다른 네트워크와의 연결, 데이터·프로그램·파일 같은 소프트웨어 자원이나 모뎀·팩스·프린터 공유, 기타 장비 등 하드웨어 자원을 공유할 수 있도록 도와주는 역할을 합니다.

서버는 사용자(클라이언트)의 요청에 의하여 서비스를 합니다. 이와 같이 구성된 시스템을 클라이언트-서버 시스템이라고 하며, 이는 하나 이상의 응용 프로그램을 상호 협력적인 환경에서 운용하는 분산처리 형태를 의미합니다. 즉, 서비스를 요청하는 클라이언트와 클라이언트의 요청을 처리하는 서버와의 협동작업을 통해서 사용자가 원하는 결과를 얻는 처리 방식이 클라이언트-서버 시스템입니다.

클라이언트의 수가 5~20대 정도인 소규모 LAN의 경우에는 한 대의 서버로 충분히 모든 서비스를 소화할 수 있지만, 대규모 LAN의 경우에는 여러 대의 서버를 배치하고, 파일 관리는 파일 서버, 프린터 제어는 프린터 서버, 인터넷 등의 외부와의 교환은 통신 서버가 담당하는 등 각각 역할을 세분화합니다.

### 운영체제


잘 알려진 서버 운영 체제로는 이를테면 FreeBSD, 솔라리스, 리눅스 등이 있습니다. 유닉스는 본래 미니컴퓨터 운영 체제였으며 전통적인 미니컴퓨터를 서버가 대체해감에 따라 서버는 효율적인 유닉스 기반의 운영 체제가 되었습니다.

서버 지향 운영 체제는 이를테면 다음과 같은 서버 환경에 적합하도록 설계되어 있는 경향이 있습니다.

1. GUI를 사용할 수 없거나 선택적으로 사용 가능
2. 다시 시작 없이 어느 정도까지는 하드웨어와 소프트웨어를 모두 다시 구성하고 업데이트할 수 있는 기능
3. 중요한 데이터를 온라인 상에서 주기적으로 백업하는 고급 백업 시설
4. 다른 볼륨이나 장치 사이의 투명한 데이터 전송
5. 유연하고 고급적인 네트워킹 기능
6. 유닉스의 데몬 및 윈도의 서비스와 같은 자동화 기능
7. 고급 사용자, 리소스, 데이터, 메모리 보호를 비롯한 꼼꼼한 시스템 보안

### 종류

1. 애플리케이션 서버

애플리케이션 서버는 사용자가 원격으로 액세스할 수 있는 애플리케이션을 호스팅하거나 배포하는 서버입니다. 웹 용 프로그램을 실행시킬 수 있도록 해주는 소프트웨어 플랫폼으로, 기본적으로 세 가지 기능을 제공합니다: 프로그램 실행 환경과 데이터베이스 접속 기능, 여러 개의 트랜잭션을 관리, 업무를 처리하는 비즈니스 로직을 수행합니다. 대표적인 애플리케이션 서버로는 Web Logic, Jeus, Tomcat이 있습니다.


2. 웹 서버

웹 서버는 웹 페이지를 배포할 수 있지만 애플리케이션을 배포하거나 호스팅할 수 없는 서버입니다. 소프트웨어적 의미로는 웹 브라우저와 같은 클라이언트로부터 HTTP 요청을 받아들이고, HTML 문서와 같은 웹페이지를 반환하는 컴퓨터 프로그램을 말하며, 하드웨어적 의미로는 이러한 프로그램을 실행하는 컴퓨터를 가리킵니다. Apache, Microsoft Internet Information Services(IIS)가 대표적인 웹 서버입니다.


3. 프록시 서버

프록시 서버는 클라이언트와 서버의 중간에 위치하여 클라이언트의 요청에 따라 각 서버에 맞게 라우팅하거나 정보를 추가, 삭제하여 전달해주는 서버입니다. 클라이언트가 자신을 통해 다른 네트워크 서비스에 간접적으로 접속할 수 있게 해주는 역할을 합니다. 프록시 서버는 요청된 내용을 캐시로 저장하여 전송 시간을 절약하고, 외부와 연결을 줄여 보안적 이점을 가집니다.


4. 메일 서버

메일 서버는 전자 메일을 수락하고 원하는 수신자에게 전자 메일을 발송해주는 서버입니다.


5. 데이터베이스 서버


데이터베이스 서버는 데이터베이스에 연결할 수 있도록 해주는 서버입니다.

## IDC

### 정의
IDC는 ‘인터넷 데이터 센터’(Internet Data Center)의 준말로, 인터넷(Internet) 연결의 핵심이 되는 서버(Server)를 한 데 모아 집중시킬 필요가 있을 때 설립하는 시설을 말합니다. 


데이터 센터는 서버 컴퓨터와 네트워크 회선 등을 제공하는 건물이나 시설을 말합니다. 즉, 디지털 데이터를 저장 및 관리하고 IT 인프라를 보관하는 물리적 건물 또는 시설입니. 서버 호텔(server hotel)이라고도 부릅다. 데이터 센터는 인터넷의 보급과 함께 폭발적으로 성장하기 시작했습니다. 인터넷 검색, 쇼핑, 게임, 교육 등 방대한 정보를 저장하고 웹 사이트에 표시하기 위해 수천, 수만 대의 서버 컴퓨터가 필요하게 되자, 이 서버 컴퓨터를 한 장소에 모아 안정적으로 관리하기 위한 목적으로 인터넷 데이터 센터를 건립하게 되었습니다. 통신업체의 데이터 센터는 인터넷 데이터 센터(Internet data center, IDC), 클라우드 서비스를 위한 데이터 센터는 클라우드 데이터 센터(cloud data center)로 부르기도 하나, 요즘 이러한 용어들의 구분은 거의 사라지고 데이터 센터라는 용어 하나로 통합되어 쓰이고 있습니다.


데이터 센터는 매일 중단 없는 서비스를 제공하기 위해, 안정적인 전력 공급과 인터넷 연결 및 보안이 중요합니다. 인터넷 데이터 센터는 주로 여러 층으로 된 고층 빌딩에 설치하며, 각 층마다 사용자 그룹별로 케이지(cage)를 설치하고 그 안에 여러 개의 랙(rack)을 설치한 뒤, 각 랙마다 스위치(switch)를 두고 여러 대의 서버 컴퓨터(server computer)를 연결하는 구조로 되어 있습니다. 또한 서버 컴퓨터에서 방출하는 열기를 식히기 위한 대용량 냉각 장치 등 일정한 온도와 습도를 유지하기 위한 항온 항습 장치를 설치하여 운영하고 있습니다.



## SSID

### 정의
SSID는 서비스 세트 식별자(Service Set Identifier)의 약자로, 무선 네트워크의 중요 식별자입니다. 기본적으로 SSID는 라우터 설정 시 Wi-Fi 네트워크에 할당되는 이름입니다. 그런 다음 라우터는 SSID를 사용하여 핫스팟을 생성하고 그 주변에서 네트워크를 브로드캐스트합니다. 그러면 SSID가 액세스 지점 역할을 하여, 노트북이나 스마트폰과 같은 주변 기기가 이를 찾아서 연결할 수 있습니다. 사용자는 기기 연결 시 SSID를 이름으로 사용하여, 사용 가능한 모든 Wi-Fi 네트워크 목록에서 사용하려는 특정 네트워크를 식별해낼 수 있습니다. 이 식별자는 나중에 같은 네트워크에 다시 자동 연결할 수 있도록 기기 내에 보관될 때가 많습니다.

SSID는 단순히 식별자로 사용되는 네트워크 이름이라는 점에 유의해야 합니다. 또한 Wi-Fi 네트워크는 대개 보안을 위해 WPA2 또는 WPA3 프로토콜을 사용합니다. 따라서 사용자는 네트워크 연결에 필요한 네트워크의 암호나 키를 받아야 합니다.



## DHCP 프로토콜
### 정의 

ESP32와 연결되면 DHC 프로토콜이 보내집니다.

DHCP(동적 호스트 구성 프로토콜)는 서버가 클라이언트에 IP 주소 지정 및 구성 정보를 동적으로 배포할 수 있도록 하는 RFC 1541(RFC 2131로 대체됨)에서 정의한 표준 프로토콜입니다. 일반적으로 DHCP 서버는 클라이언트에 최소한 다음 기본 정보를 제공합니다.

* IP 주소

* 서브넷 마스크

* DNS(Domain Name Service) 서버 주소 및 WINDOWS WINS(인터넷 이름 서비스) 서버 주소와 같은 기본 GatewayOther 정보도 제공할 수 있습니다. 시스템 관리자는 클라이언트로 구문 분석되는 옵션을 사용하여 DHCP 서버를 구성합니다.


## 실습

### 간단한 웹 서버 제작

1. 노트북과 ESP32-dekit를 연결합니다.

2. 노트북을 코드에 적힌 것과 같은 Wi-Fi에 연결 후 아래 코드를 실행합니다.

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


3. 시리얼 모니터에 나온 IP를 인터넷 창에 입력합니다.

![image](https://github.com/202010112/hansei-web/assets/117960031/279842fd-992a-4244-ad1e-9b208243ba8e)


4. 연결을 확인합니다.

![image](https://github.com/202010112/hansei-web/assets/117960031/7ead1d88-19b2-47ba-8fba-8ce7022cd6c5)




### 문제


1. 아래 이미지처럼 시리얼 모니터에 IP가 출력되지 않는 문제가 생겼습니다.


![image](https://github.com/202010112/hansei-web/assets/117960031/449395bd-83ea-4461-93c8-6e065ee11c96)



> 해결

코드의 출력 속도와 시리얼 모니터의 출력 속도가 달라 생긴 일이었습니다.
아래 이미지처럼 출력 속도를 같게 만드니 해결되었습니다.

![111](https://github.com/202010112/hansei-web/assets/117960031/d5df5b4c-c1b3-4075-b68f-55645591d3ca)



2. IP 주소를 입력해도 페이지가 뜨지 않았습니다.

![image](https://github.com/202010112/hansei-web/assets/117960031/00ff7935-d105-4ac3-8c17-101abb1f825e)


> 해결

노트북과 ESP32가 같은 Wi-Fi를 사용하지 않아 일어난 일이었습니다.
같은 Wi-Fi를 사용하니 무사히 연결되었습니다.


### LED 제어 웹 서버


1. 라이브러리에서 ESPAsyncWebSrv 를 찾아 다운받아줍니다.

![image](https://github.com/202010112/hansei-web/assets/117960031/31358248-718c-4490-931d-39f5af65ee49)

2. 노트북을 코드에 적힌 것과 같은 Wi-Fi에 연결 후 아래 코드를 실행합니다.
ssid와 password는 esp32와 노트북에 연결된 Wi-Fi의 ssid와 password를 입력해주시면 됩니다.


<details>
    <summary>자세히</summary>

<!-- summary 아래 한칸 공백 두고 내용 삽입 -->

```
// Import required libraries
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>

// Replace with your network credentials
const char* ssid = "Lim";
const char* password = "urcg4238";

// 현재 출력 상태를 저장하는 보조 변수
String output2State = "off";

// GPIO 핀에 출력 변수 할당
const int output2 = 2;

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
  <style>
    html { font-family: Helvetica; display: inline-block; 
            margin: 0px auto; text-align: center; }
    .button { background-color: #4CAF50; border: none; 
              color: white; padding: 16px 40px; text-decoration: none; 
              font-size: 30px; margin: 2px; cursor: pointer; }
    .button2 { background-color: #555555; }
  </style>
</head>
<body>
  <h1>ESP32 웹 서버</h1>
  <p>GPIO 2 - 상태 %STATE%</p>
  %BUTTON%
</body>
</html>
)rawliteral";

// Replaces placeholder with button section in your web page
String processor(const String& var){
  //Serial.println(var);
  if(var == "STATE")
  {
    return output2State;
  }
  if(var == "BUTTON"){
    String buttons = "";
    
    if (output2State == "off")
    {
      buttons += "<p><a href=\"/2/on\"> \
                  <button class=\"button\">ON</button></a></p>";
    }
    else
    {
      buttons += "<p><a href=\"/2/off\"> \
                  <button class=\"button button2\">OFF</button></a></p>";
    }
    return buttons;
  }
  return String();
}

void setup(){
  // Serial port for debugging purposes
  Serial.begin(115200);
  delay(3000);

  // 출력 변수를 출력으로 초기화
  pinMode(output2, OUTPUT);
  // 출력을 LOW로 설정
  digitalWrite(output2, LOW);
  
  // SSID와 비밀번호로 Wi-Fi 네트워크에 연결
  Serial.print("연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  // 로컬 IP 주소 출력 및 웹 서버 시작
  Serial.println("");
  Serial.println("Wi-Fi 연결됨.");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
  
  // Route for root / web page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/on 
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/off
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    request->send_P(200, "text/html", index_html, processor);
  });
  
  // Start server
  server.begin();
}

void loop() {

}

```

</details>


3. 시리얼 모니터에 나온 IP 주소를 입력합니다.

![image](https://github.com/202010112/hansei-web/assets/117960031/40e844db-eccc-40e2-9036-a48cb58fa984)



