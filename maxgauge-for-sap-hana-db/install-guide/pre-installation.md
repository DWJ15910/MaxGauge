# Pre-Installation

## 사전 준비사항[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/Pre-Installation#1-%EC%82%AC%EC%A0%84-%EC%A4%80%EB%B9%84%EC%82%AC%ED%95%AD)

MaxGauge For HANA(이하 MFH)를 설치하기 위해서는 아래와 같은 준비사항이 필요합니다. 설정에 필요한 부분은 _‘<mark style="color:red;">MaxGauge AP Server</mark>’_ / _‘<mark style="color:red;">Target DB Server</mark>’_ / _‘<mark style="color:red;">Client Layer</mark>’_ 세가지 부분으로 이루어져 있으며, 아래 내용이 사전에 준비되어 있어야 원활한 설치가 가능합니다.

## 1. MaxGauge AP Server (PlatformJS / DataGather / Repository DB)[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/Pre-Installation#1-maxgauge-ap-server-platformjs--datagather--repository-db) <a href="#id-1-maxgauge-ap-server-platformjs--datagather--repository-db" id="id-1-maxgauge-ap-server-platformjs--datagather--repository-db"></a>

### **1.1. AP Server Spec**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/Pre-Installation#11-ap-server-spec)

AP Server의 권장/최소 사양은 아래와 같습니다.

* OS : Redhat Enterprise Linux 6(CentOS 6), 64-bit 권장
* DB : PostgreSQL v.12
* CPU : 8Core 이상 (권장) / 4Core (최소)
* RAM : 16GB 이상 (권장) / 8GB (최소)
* DISK : 고객사 Indexserver 수 및 Transaction 양에 따라 변경

### **1.2. Pre-Installation Programs**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/Pre-Installation#12-pre-installation-programs)

* JDK 1.8 (64Bit) 이상의 Version이 설치되어 있어야 합니다.

### **1.3. Network Port**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/Pre-Installation#13-network-port)

* MFH는 _MaxGauge AP Server(로그 수집 서버)_ 와 _사용자(End User)_ 간에 _WebSocket Port(8080)_ 가 개방되어야 접속 및 사용이 가능합니다
* 로그 수집 서버에서 Target Server에 SQL Port를 통한 접근이 가능해야 합니다. 방화벽 및 DB 보안 프로그램에 대한 확인이 필요합니다.
* Port Open List
  1. AP Server ---- ( SQL Port ) ----> Target Tenant DB
  2. User PC ---- ( 8044(Default) ) ----> AP Server
  3. AP Server ---- ( (5432(Default) ) ----> Repository DB

***

## 2. Target Server (Monitoring 대상 서버, 운영 서버)[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/Pre-Installation#2-target-server-monitoring-%EB%8C%80%EC%83%81-%EC%84%9C%EB%B2%84-%EC%9A%B4%EC%98%81-%EC%84%9C%EB%B2%84) <a href="#id-2-target-server-monitoring" id="id-2-target-server-monitoring"></a>

### **2.1. Network Port**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/Pre-Installation#11-network-port)

* 로그 수집 서버와 Target Tenant DB간에 SQL Port를 통한 접근이 필요합니다. 방화벽 및 보안 프로그램에 대한 확인이 필요합니다.
* 예) System DB : SQL Port (39013) Tenant DB : SQL Port (39015)

### **2.2. HANA DB 계정**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/Pre-Installation#12-hana-db-%EA%B3%84%EC%A0%95)

* MFH 설치 시 모니터링 대상이 되는 Tenant DB 및 SYSTEM DB 각각에 DB User 생성 및 권한 부여가 필요합니다. **(SYSTEM 계정 사용 가능한 경우, 별도의 DB 계정 생성을 하지 않습니다.)**
* DB 계정 생성 시 필요한 권한 리스트 (하단 스크립트를 통하여 결과 추출 후, 출력된 결과를 수행)

**필요 권한 출력 스크립트**

```
SELECT 'DROP ROLE MAXGAUGE_ADMINISTRATOR_ROLE;' AS A FROM DUMMY 
UNION ALL 
SELECT 'DROP ROLE MAXGAUGE_SYSTEM_ROLE;' AS A FROM DUMMY 
UNION ALL 
SELECT 'CREATE ROLE MAXGAUGE_ADMINISTRATOR_ROLE;' AS A FROM DUMMY 
UNION ALL 
SELECT 'CREATE ROLE MAXGAUGE_SYSTEM_ROLE;' FROM DUMMY 
UNION ALL 
SELECT 'GRANT ' ||ROLE_NAME||' TO MAXGAUGE_SYSTEM_ROLE WITH ADMIN OPTION;' FROM GRANTED_ROLES WHERE GRANTEE='SYSTEM' AND ROLE_NAME <> 'PUBLIC' AND ROLE_NAME NOT LIKE 'MAXGAUGE_%' 
UNION ALL 
SELECT 'GRANT ABAP_SYS_REPO TO MAXGAUGE_SYSTEM_ROLE WITH ADMIN OPTION;' FROM DUMMY 
UNION ALL 
SELECT 'GRANT ' ||PRIVILEGE|| ' TO MAXGAUGE_SYSTEM_ROLE WITH ADMIN OPTION; FROM GRANTED_PRIVILEGES WHERE PRIVILEGE <> 'DATA ADMIN' AND PRIVILEGE NOT LIKE '%ENCRYPTION KEYPAIR' AND GRANTEE = 'SYSTEM' AND OBJECT_TYPE='SYSTEMPRIVILEGE' AND IS_GRANTABLE= 'TRUE' 
UNION ALL 
SELECT 'GRANT ' ||PRIVILEGE|| ' ON "' || SCHEMA_NAME || '"."' || OBJECT_NAME || '" TO MAXGAUGE_SYSTEM_ROLE WITH GRANT OPTION;' FROM GRANTED_PRIVILEGES WHERE GRANTEE = 'SYSTEM' AND OBJECT_TYPE <> 'SYSTEMPRIVILEGE' AND IS_GRANTABLE= 'TRUE' AND OBJECT_NAME IS NOT NULL AND SCHEMA_NAME IS NOT NULL 
UNION ALL 
SELECT 'GRANT ' || PRIVILEGE || ' ON SCHEMA "' || SCHEMA_NAME || '" TO MAXGAUGE_SYSTEM_ROLE WITH GRANT OPTION;' FROM GRANTED_PRIVILEGES WHERE GRANTEE = 'SYSTEM' AND OBJECT_TYPE <> 'SYSTEMPRIVILEGE' AND IS_GRANTABLE= 'TRUE' AND OBJECT_NAME IS NULL AND SCHEMA_NAME IS NOT NULL 
UNION ALL 
SELECT 'GRANT ' || PRIVILEGE || ' ON "' || OBJECT_NAME || '" TO MAXGAUGE_SYSTEM_ROLE WITH GRANT OPTION;' FROM GRANTED_PRIVILEGES WHERE GRANTEE='SYSTEM' AND OBJECT_TYPE='REPO' AND IS_GRANTABLE= 'TRUE' 
UNION ALL 
SELECT 'GRANT MAXGAUGE_SYSTEM_ROLE TO MAXGAUGE_ADMINISTRATOR_ROLE WITH ADMIN OPTION;' FROM DUMMY
```

**결과 SAMPLE**

```
DROP ROLE MAXGAUGE_ADMINISTRATOR_ROLE; 
CREATE ROLE MAXGAUGE_ADMINISTRATOR_ROLE; 
DROP ROLE MAXGAUGE_SYSTEM_ROLE; 
CREATE ROLE MAXGAUGE_SYSTEM_ROLE; 
GRANT MODELING TO MAXGAUGE_SYSTEM_ROLE WITH ADMIN OPTION; 
GRANT CONTENT_ADMIN TO MAXGAUGE_SYSTEM_ROLE WITH ADMIN OPTION; 
GRANT BI_META_DATA_CONSUMER TO MAXGAUGE_SYSTEM_ROLE WITH ADMIN OPTION; 
…(생략) 
MAXGAUGE_SYSTEM_ROLE to MAXGAUGE_ADMINISTRATOR_ROLE WITH ADMIN OPTION;
```

## 3. Client Layer[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/Pre-Installation#3-client-layer) <a href="#id-3-client-layer" id="id-3-client-layer"></a>

### **3.1. Web Browser**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/Pre-Installation#31--web-browser)

Google Chrome Browser만 지원합니다. (IE,기타 브라우저 미 지원)

* 버전 : Chrome 91 이상(권장)
* 해상도 : 1920 x 1200 이상(권장)

### **3.2. Network Port**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/Pre-Installation#32-network-port)

MFH는 MaxGauge AP Server(로그 수집 서버)와 사용자(End User)간에 WebSocket Port (8080)가 개방되어야 접속 및 사용이 가능합니다.
