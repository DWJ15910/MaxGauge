# 연계 가이드

## MFO MFJ 연계 가이드

### 1. 설치 전 확인 사항[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Oracle/%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C/MFO_MFJ%20%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C#1-%EC%84%A4%EC%B9%98-%EC%A0%84-%ED%99%95%EC%9D%B8-%EC%82%AC%ED%95%AD) <a href="#id-1" id="id-1"></a>

#### 1) 제품별 버전 확인[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Oracle/%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C/MFO_MFJ%20%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C#1-%EC%A0%9C%ED%92%88%EB%B3%84-%EB%B2%84%EC%A0%84-%ED%99%95%EC%9D%B8) <a href="#id-1" id="id-1"></a>

* MFO : 2022년 3월 버전부터
* MFJ : 2021년 12월 버전부터

#### 2) 연계 할 InterMax PJS 주소 및 설치 경로 확인[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Oracle/%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C/MFO_MFJ%20%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C#2-%EC%97%B0%EA%B3%84-%ED%95%A0-intermax-pjs-%EC%A3%BC%EC%86%8C-%EB%B0%8F-%EC%84%A4%EC%B9%98-%EA%B2%BD%EB%A1%9C-%ED%99%95%EC%9D%B8) <a href="#id-2-intermax-pjs" id="id-2-intermax-pjs"></a>

* EX) [http://115.178.73.62:8082](http://115.178.73.62:8082/)

### 2. PlatformJS 옵션 설정[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Oracle/%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C/MFO_MFJ%20%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C#2-platformjs-%EC%98%B5%EC%85%98-%EC%84%A4%EC%A0%95) <a href="#id-2-platformjs" id="id-2-platformjs"></a>

* \<PJS\_HOME>/config/config.json 파일에 InterMax PlatformJS의 IP와 Port 기입

```
 "urls": {
            "mfj": "10.10.32.228:8082" ← 연계 할 MFJ의 IP주소와 Port 번호 기입
         },
```

### 3. Repository DB 설정[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Oracle/%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C/MFO_MFJ%20%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C#3-repository-db-%EC%84%A4%EC%A0%95) <a href="#id-3-repository-db" id="id-3-repository-db"></a>

#### 1) InterMax 연계 컬럼 활성화를 위해 접속 유저별 Grid 설정 삭제[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Oracle/%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C/MFO_MFJ%20%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C#1-intermax-%EC%97%B0%EA%B3%84-%EC%BB%AC%EB%9F%BC-%ED%99%9C%EC%84%B1%ED%99%94%EB%A5%BC-%EC%9C%84%ED%95%B4-%EC%A0%91%EC%86%8D-%EC%9C%A0%EC%A0%80%EB%B3%84-grid-%EC%84%A4%EC%A0%95-%EC%82%AD%EC%A0%9C) <a href="#id-1-intermax-grid" id="id-1-intermax-grid"></a>

```
        delete from apm_web_env where upper(env_key) like '%GRID%' and user_id=사용자id ;
```

#### 2) InterMax 연계 컬럼 활성화를 위한 env key 추가[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Oracle/%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C/MFO_MFJ%20%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C#2-intermax-%EC%97%B0%EA%B3%84-%EC%BB%AC%EB%9F%BC-%ED%99%9C%EC%84%B1%ED%99%94%EB%A5%BC-%EC%9C%84%ED%95%9C-env-key-%EC%B6%94%EA%B0%80) <a href="#id-2-intermax-env-key" id="id-2-intermax-env-key"></a>

```
        insert into apm_web_env(env_key, value) 
        values ('INTERMAX_URL' , 'http://10.10.32.228:8082/intermax/?txnConnect=1&mxgConnect=1') ;
```

### 4. PlatformJS 서비스 재기동[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Oracle/%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C/MFO_MFJ%20%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C#4-platformjs-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%9E%AC%EA%B8%B0%EB%8F%99) <a href="#id-4-platformjs" id="id-4-platformjs"></a>

* PJS, PJS\_OBSD 재기동

### 5. 연계 정보의 확인[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Oracle/%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C/MFO_MFJ%20%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C#5-%EC%97%B0%EA%B3%84-%EC%A0%95%EB%B3%B4%EC%9D%98-%ED%99%95%EC%9D%B8) <a href="#id-5" id="id-5"></a>

#### 1) RTM > MFJ 의 Active Transaction Detail View 로 연계[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Oracle/%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C/MFO_MFJ%20%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C#1-rtm--mfj-%EC%9D%98-active-transaction-detail-view-%EB%A1%9C-%EC%97%B0%EA%B3%84) <a href="#id-1-rtm-mfj-active-transaction-detail-view" id="id-1-rtm-mfj-active-transaction-detail-view"></a>

* Active Sessions > 마우스 우 클릭 > Active Transaction Detail
* Lock Tree > 마우스 우 클릭 > Active Transaction Detail

#### 2) PA > MFJ 의 Active Transaction Detail 로 연계 (실행중인 세션)[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Oracle/%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C/MFO_MFJ%20%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C#2-pa--mfj-%EC%9D%98-active-transaction-detail-%EB%A1%9C-%EC%97%B0%EA%B3%84-%EC%8B%A4%ED%96%89%EC%A4%91%EC%9D%B8-%EC%84%B8%EC%85%98) <a href="#id-2-pa-mfj-active-transaction-detail" id="id-2-pa-mfj-active-transaction-detail"></a>

* Performance Trend > 1분 Trend > Active Sessions > 마우스 우 클릭 > Active Transaction Detail
* Performance Trend > Lock Tree > 마우스 우 클릭 > Active Transaction Detail

#### 3) PA > MFJ 의 Transaction Detail View 로 연계 (종료된 세션)[​](https://docs.exemone.com/Maxgauge/MaxGauge%20for%20Oracle/%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C/MFO_MFJ%20%EC%97%B0%EA%B3%84%20%EA%B0%80%EC%9D%B4%EB%93%9C#3-pa--mfj-%EC%9D%98-transaction-detail-view-%EB%A1%9C-%EC%97%B0%EA%B3%84-%EC%A2%85%EB%A3%8C%EB%90%9C-%EC%84%B8%EC%85%98) <a href="#id-3-pa-mfj-transaction-detail-view" id="id-3-pa-mfj-transaction-detail-view"></a>

* Performance Trend > 1분 Trend > Active Sessions > 마우스 우 클릭 > Transaction Detail
* Performance Trend > Lock Tree > 마우스 우 클릭 > Transaction Detail

{% hint style="info" %}
info

관련 URL : [https://doc.clickup.com/25540965/p/h/rbeb5-1505720/e58c1e82c4859db](https://doc.clickup.com/25540965/p/h/rbeb5-1505720/e58c1e82c4859db)
{% endhint %}
