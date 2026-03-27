# MaxGauge For Tibero 설치 준비 사항

MaxGauge 를 설치하기 이전에 시스템과 네트웍 환경에 대해서 아래와 같은 준비를 해야 합니다.

<figure><img src="../../.gitbook/assets/image (2943).png" alt=""><figcaption></figcaption></figure>

## 1. DB Server 준비사항[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Tibero/Requirement/MaxGauge%20For%20Tibero%20%EC%84%A4%EC%B9%98%20%EC%A4%80%EB%B9%84%20%EC%82%AC%ED%95%AD#1-db-server-%EC%A4%80%EB%B9%84%EC%82%AC%ED%95%AD) <a href="#id-1-db-server" id="id-1-db-server"></a>

### 1.1. O/S User 생성[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Tibero/Requirement/MaxGauge%20For%20Tibero%20%EC%84%A4%EC%B9%98%20%EC%A4%80%EB%B9%84%20%EC%82%AC%ED%95%AD#11-os-user-%EC%83%9D%EC%84%B1) <a href="#id-11-os-user" id="id-11-os-user"></a>

maxgauge 용 O/S User 를 생성해야 합니다. 이 User 는 Tibero user 가 사용하는 Group 에 속해 있어야 하며 profile 도 동일하여 tbsql 접속이 가능해야 합니다.

### 1.2. Disk Space 준비[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Tibero/Requirement/MaxGauge%20For%20Tibero%20%EC%84%A4%EC%B9%98%20%EC%A4%80%EB%B9%84%20%EC%82%AC%ED%95%AD#12-disk-space-%EC%A4%80%EB%B9%84) <a href="#id-12-disk-space" id="id-12-disk-space"></a>

MaxGauge RTS agent 는 실시간으로 데이터를 전달받아 DB 에 저장하지만 네트워크 통신 장애 등이 발생 할 경우 유실을 방지하기 위해 서버에 지정한 사이즈만큼 데이터를 보관합니다. (디폴트 2G)

* 설치 위치 : **/home/maxgauge (변경가능)**

#### 1.3. Port 준비[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Tibero/Requirement/MaxGauge%20For%20Tibero%20%EC%84%A4%EC%B9%98%20%EC%A4%80%EB%B9%84%20%EC%82%AC%ED%95%AD#13-port-%EC%A4%80%EB%B9%84) <a href="#id-13-port" id="id-13-port"></a>

그림과 같이 포트 필요합니다. ( 임의의 포트 부여 가능 )

***

## 2. 수집 Server 준비사항[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Tibero/Requirement/MaxGauge%20For%20Tibero%20%EC%84%A4%EC%B9%98%20%EC%A4%80%EB%B9%84%20%EC%82%AC%ED%95%AD#2-%EC%88%98%EC%A7%91-server-%EC%A4%80%EB%B9%84%EC%82%AC%ED%95%AD) <a href="#id-2-server" id="id-2-server"></a>

운영체제 : 64bit Windows 또는 Linux 운영체제 설치작업을 하는 PC 에서 Target DB 에 접속이 가능해야 합니다.

(**Telnet** 접속이 가능해야 하며, 설치 파일을 전송 위해 **FTP 통신** 이 가능해야 합니다.) Java 1.8 이 필요합니다.

### 2.1. Repository Server 요구 스펙[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Tibero/Requirement/MaxGauge%20For%20Tibero%20%EC%84%A4%EC%B9%98%20%EC%A4%80%EB%B9%84%20%EC%82%AC%ED%95%AD#21-repository-server-%EC%9A%94%EA%B5%AC-%EC%8A%A4%ED%8E%99) <a href="#id-21-repository-server" id="id-21-repository-server"></a>

* Memory : **8GB** 이상 (Postgresql DB : 4G / Data Gather Master : 1G / Slave : 3G 사용 예상)
* Disk : 용량이 많을수록 장기간의 데이터를 Logging 할 수 있습니다. (6 개월 보관 기준 **600G**)
* CPU : **8Core** 이상

### 2.2. Client PC 준비사항[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Tibero/Requirement/MaxGauge%20For%20Tibero%20%EC%84%A4%EC%B9%98%20%EC%A4%80%EB%B9%84%20%EC%82%AC%ED%95%AD#22-client-pc-%EC%A4%80%EB%B9%84%EC%82%AC%ED%95%AD) <a href="#id-22-client-pc" id="id-22-client-pc"></a>

Chrome 63Version 이상이 필요합니다.(Chrome 만 지원 /모바일 버전 제외) 권장 해상도: 1600 \* 1200 이상 (권장)

***

## 3. 데몬 빌드 관련(중요)[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Tibero/Requirement/MaxGauge%20For%20Tibero%20%EC%84%A4%EC%B9%98%20%EC%A4%80%EB%B9%84%20%EC%82%AC%ED%95%AD#3-%EB%8D%B0%EB%AA%AC-%EB%B9%8C%EB%93%9C-%EA%B4%80%EB%A0%A8%EC%A4%91%EC%9A%94) <a href="#id-3" id="id-3"></a>

* 데몬 빌드를 위해 고객사에 설치 된 Tibero 바이너리 파일이 필요합니다. 빌드 소요시간은 1 주일 가량 소요 되며 바이너리 테스트 후 API 에 문제가 있을 시 Maxgauge 를 위한 API 수정이 필요 할 수도 있습니다.
