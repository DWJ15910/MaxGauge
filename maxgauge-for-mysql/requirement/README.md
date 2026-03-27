# Requirement

## Requirement

### Target DB 서버[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20MySQL/Requirement/#target-db-%EC%84%9C%EB%B2%84) <a href="#target-db" id="target-db"></a>

* OS(64bit) : Redhat Enterprise Linux 6(CentOS 6)이후, Windows Server 2008 이후
* DBMS(64bit) : MySQL 5.6이후(Community판, Enterprise판), MariaDB 10.X이후
* CPU(평균) : (인스턴스 당) 0\~3%
* 메모리(평균) : (인스턴스 당) 10MB이하
* SQL실행용 DB사용자 : Maxgauge 데이터 수집용 DB 계정 필요 (※ 해당 계정에는 Select, process, super, replication client 권한 필요)
* Process 확인 요청 : MySQL Error, Slowquery log 수집을 위한 파일 경로 필요

### Repository 서버[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20MySQL/Requirement/#repository-%EC%84%9C%EB%B2%84) <a href="#repository" id="repository"></a>

* OS(64bit) : Redhat Enterprise Linux 6(CentOS 6)이후, Windows Server 2008 이후
* Repository DBMS(64bit) : MySQL 5.6이후, PostgreSQL v9.6 \~ v13.2
* CPU : 4Core이상
* 메모리 : 8GB이상
* 디스크 용량 : 150GB 이상 (500MB/하루/1인스턴스300일 분)
* DB : MYSQL 5.7 이후 정식버전
* SQL실행용 DB사용자 : Maxgauge 데이터 수집용 DB 계정 필요 (Database, Table, Function, Procedure, View 등등 대부분 CRUD 권한을 가진 계정)

### 클라이언트[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20MySQL/Requirement/#%ED%81%B4%EB%9D%BC%EC%9D%B4%EC%96%B8%ED%8A%B8) <a href="#undefined" id="undefined"></a>

* 브라우저 : Google Chrome만 지원 / Chrome 버전 권장 : 95.x이상 , 최소 : 88.x이상
* 해상도: 권장 190&#x32;_&#x31;200" , 최소 102&#x34;_&#x37;68
* CPU : 2 Core 이상
* 메모리 : 1GB이상
