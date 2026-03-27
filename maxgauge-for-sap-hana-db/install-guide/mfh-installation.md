# MFH Installation

## MFH 패키지 설치하기[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#mfh-%ED%8C%A8%ED%82%A4%EC%A7%80-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0) <a href="#mfh" id="mfh"></a>

### 1. MFH 패키지 다운로드[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#1-mfh-%ED%8C%A8%ED%82%A4%EC%A7%80-%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C) <a href="#id-1-mfh" id="id-1-mfh"></a>

```
예) mfh-2.0.231012.01.tar // 파일명
```

### 2. Repository 서버에 파일 복사[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#2-repository-%EC%84%9C%EB%B2%84%EC%97%90-%ED%8C%8C%EC%9D%BC-%EB%B3%B5%EC%82%AC) <a href="#id-2-repository" id="id-2-repository"></a>

```
예) mobaxterm을 이용한 파일 복사
```

### 3. 압축 해제 및 설치[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#3-%EC%95%95%EC%B6%95-%ED%95%B4%EC%A0%9C-%EB%B0%8F-%EC%84%A4%EC%B9%98) <a href="#id-3" id="id-3"></a>

#### **3.1. 압축 풀기**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#31-%EC%95%95%EC%B6%95-%ED%92%80%EA%B8%B0)

```
tar -zxvf [파일명] //.tar.gz 일 때
tar -xvf [파일명] // .tar 일 때
```

#### **3.2. 권한 설정**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#32-%EA%B6%8C%ED%95%9C-%EC%84%A4%EC%A0%95)

```
chmod 777 *
```

#### **3.3. admin.sh 실행**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#33-adminsh-%EC%8B%A4%ED%96%89)

```
./admin.sh
```

<div align="left"><figure><img src="../../.gitbook/assets/image (508).png" alt=""><figcaption></figcaption></figure></div>

#### **3.4. Configuration Settings**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#34-configuration-settings)

AP Server 포트 지정 및 Repository 접속 정보 등의 옵션을 지정합니다.

```
Select the menu
: 1
```

<div align="left"><figure><img src="../../.gitbook/assets/image (509).png" alt=""><figcaption></figcaption></figure></div>

<table><thead><tr><th width="367">옵션 명</th><th>설명</th></tr></thead><tbody><tr><td>Server_Port</td><td>Server Port를 지정합니다. 기본 포트 값은 8044 입니다.</td></tr><tr><td>Repository_PostgreSQL_DB_IP</td><td>Repository DB IP를 지정합니다. 기본 값은 127.0.0.1 입니다.</td></tr><tr><td>Repository_DB_Port</td><td>Repository DB Port를 지정합니다. 기본 값은 5432 입니다.</td></tr><tr><td>Repository_DB_Name</td><td>Repository DB명을 <strong>★영문</strong> 으로 지정합니다. 기본 값은 MFH 입니다.</td></tr><tr><td>Repository_DB_User</td><td>Repository DB 접속 Username을 지정합니다. 기본 값은 postgres 입니다.</td></tr><tr><td>Repository_DB_Password</td><td>Repository DB 접속 비밀번호를 지정합니다. 기본 값은 postgres 입니다.</td></tr><tr><td>Repository_Partition_Schedule_Drop_Cron</td><td>Repository 파티션 테이블 작업에 대한 Cron 옵션을 지정합니다. 기본 값은 0 0 03 * * ? 입니다.</td></tr><tr><td>Java Memory(MB)</td><td>Maxgauge.jar 파일의 메모리 사용 옵션을 지정합니다. 기본 값은 2048MB 입니다.</td></tr></tbody></table>

#### **3.5. Repository 설치**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#35-repository-%EC%84%A4%EC%B9%98)

Repository DB를 설치합니다.

```
Select the menu
: 2
```

***

### 4. Server 실행[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#4-server-%EC%8B%A4%ED%96%89) <a href="#id-4-server" id="id-4-server"></a>

```
./start.sh
./stop.sh // Server 종료
./status.sh // Server PID 출력
```

***

### 5. Web 접속[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#5-web-%EC%A0%91%EC%86%8D) <a href="#id-5-web" id="id-5-web"></a>

```
[ip]:[port]
```

## MFH 패치하기[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#mfh-%ED%8C%A8%EC%B9%98%ED%95%98%EA%B8%B0) <a href="#mfh" id="mfh"></a>

### 1. MFH 패치 파일 다운로드[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#1-mfh-%ED%8C%A8%EC%B9%98-%ED%8C%8C%EC%9D%BC-%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C) <a href="#id-1-mfh" id="id-1-mfh"></a>

```
예) MFH_BE_20231012.zip // 파일명
```

### 2. 서버 패치하기[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#2-%EC%84%9C%EB%B2%84-%ED%8C%A8%EC%B9%98%ED%95%98%EA%B8%B0) <a href="#id-2" id="id-2"></a>

#### **2.1. MFH 종료**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#21-mfh-%EC%A2%85%EB%A3%8C)

```
./stop.sh
```

#### **2.2. 파일 교체 후 압축 해제**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#22-%ED%8C%8C%EC%9D%BC-%EA%B5%90%EC%B2%B4-%ED%9B%84-%EC%95%95%EC%B6%95-%ED%95%B4%EC%A0%9C)

```
unzip [파일명]
```

#### **2.3. maxgauge.jar 파일 생성 확인**

<div align="left"><figure><img src="../../.gitbook/assets/image (510).png" alt=""><figcaption></figcaption></figure></div>

**2.4. MFH 재기동**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#24-mfh-%EC%9E%AC%EA%B8%B0%EB%8F%99)

```
./start.sh
```

***

### 3. 화면 패치[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#3-%ED%99%94%EB%A9%B4-%ED%8C%A8%EC%B9%98) <a href="#id-3" id="id-3"></a>

#### **3.1. MFH 종료**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#31-mfh-%EC%A2%85%EB%A3%8C)

```
./stop.sh
```

#### **3.2. maxgauge 폴더에서 압축 해제**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#32-maxgauge-%ED%8F%B4%EB%8D%94%EC%97%90%EC%84%9C-%EC%95%95%EC%B6%95-%ED%95%B4%EC%A0%9C)

```
cd maxgauge
unzip [파일명]
```

<div align="left"><figure><img src="../../.gitbook/assets/image (511).png" alt=""><figcaption></figcaption></figure></div>

#### **3.3. 파일 확인**

<div align="left"><figure><img src="../../.gitbook/assets/image (512).png" alt=""><figcaption></figcaption></figure></div>

#### **3.4. 재기동**[**​**](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20SAP%20HANA%20DB/Installation/MFH%20Installation#34-%EC%9E%AC%EA%B8%B0%EB%8F%99)

```
./start.sh
```
