# 상세페이지 관련 API

## 항로표지 이미지
- **URL**: `/beacon/image?id={항로표지ID}`
- **method**: GET
- **input**: 쿼리 파라미터 id - 원하는 항로표지 ID
- **return**: 항로표지의 이미지
- **기능**: 전달된 ID에 해당하는 항로표지의 이미지를 반환한다.

## 항로표지 상세 정보
- **URL**: `/beacon/detailInfo?id={항로표지ID}`
- **method**: GET
- **input**:  쿼리 파라미터 id - 조회하고자하는 항로표지 ID
- **return**:
```
{
   basicInfo: {항로표지 기본 정보},
   featureInfo: {항로표지 장비 정보},
   inspectionInfo: {항로표지 정비 정보},
}
```
- **기능**: 전달된 ID에 해당하는 항로표지의 상세정보를 반환한다. 각 항목의 정보 형식은 다음과 같다.
   - 항로표지 기본 정보: 항로표지 테이블의 칼럼을 키값으로 갖는 JSON 객체
   - 항로표지 장비 정보: 항로표지에 존재하는 장비(light, solarbattery, batterycharge, storagebattery, racon, rtu, ais)별로 각 장비의 설치 이력을 리스트 형태로 가지는 JSON 객체, 기본적으로 설치 일자를 기준으로 정렬되고 철거되지 않은 장비는 예외적으로 리스트의 맨 앞에 위치한다
      - 장비 테이블 이력에 설치된 상비가 beacon, rtu인 경우 아래와 같은 형태를 가진다
      - ex) `{beacon: [장비 테이블 이력...], rtu: [장비 테이블 이력...]}`
   - 항로표지 정비 이력 정보: DB 내에 저장된 정비 이력을 리스트로 가진다, 정비 시작 일자를 기준으로 정렬한다.
```
{
   basicInfo: {
      beacon_id: "항로표지 식별자",
      beacon_name: "항로표지 이름",
      beacon_type: "항로표지 종류",
      beacon_lat: "항로표지 위도",
      beacon_lng: "항로표지 경도",
      beacon_group: "항로표지 소유",
      beacon_purpose: "항로표지 설치목적",
      beacon_office: "항로표지 관할청",
      beacon_installDate: "항로표지 설치일자",
      beacon_color: "항로표지 색깔",
      beacon_lightColor: "항로표지 등색깔",
      beacon_lightCharacteristic: "항로표지 등질",
      beacon_lightSignalPeriod: "항로표지 등주기"
   },
   featureInfo: {
      light: [{
         feature_id: "장비 ID",
         feature_installDate: "장비 설치 일자",
         feature_uninstallDate: "장비 철거 일자"
      }...],
      solarbattery: [{
         feature_id: "장비 ID",
         feature_installDate: "장비 설치 일자",
         feature_uninstallDate: "장비 철거 일자"
      }...],
      batterycharge: [{
         feature_id: "장비 ID",
         feature_installDate: "장비 설치 일자",
         feature_uninstallDate: "장비 철거 일자"
      }...],
      storagebattery: [{
         feature_id: "장비 ID",
         feature_installDate: "장비 설치 일자",
         feature_uninstallDate: "장비 철거 일자"
      }...],
      racon: [{
         feature_id: "장비 ID",
         feature_installDate: "장비 설치 일자",
         feature_uninstallDate: "장비 철거 일자"
      }...],
      rtu: [{
         feature_id: "장비 ID",
         feature_installDate: "장비 설치 일자",
         feature_uninstallDate: "장비 철거 일자"
      }...],
      ais: [{
         feature_id: "장비 ID",
         feature_installDate: "장비 설치 일자",
         feature_uninstallDate: "장비 철거 일자"
      }...],
   },
   inspectionInfo: [{
      inspection_id: "점검 ID",
      inspection_inspector: "점검자",
      inspection_purpose: "장비 목적",
      inspection_content: "점검 내용",
      inspection_note: "비고",
      inspection_startDate: "점검 시작 일자",
      inspection_endDate: "점검 종료 일자"
   }]
}
```

## 항로표지 신호 정보
- **URL**: `/beacon/signalInfo?id={항로표지ID}`
- **method**: GET
- **input**:  쿼리 파라미터 id - 조회하고자하는 항로표지 ID
- **return**:
```
{
   light: "true" | "false" | null,
   solarbattery: "true" | "false" | null,
   batterycharge: "true" | "false" | null,
   storagebattery: "true" | "false" | null,
   racon: "true" | "false" | null,
   rtu: "true" | "false" | null,
   ais: "true" | "false" | null
}
```
- **기능**: DB에 저장된 항로표지 측정 데이터로부터 데이터 수신 여부 현황을 파악하여 장비별로 true | false 형태로 표현

## 항로표지 예측 및 분석 정보
### 예측 로그 조회(가장 최근)
- **URL**: `/beacon/predictionInfo/latest?id={항로표지ID}`
- **method**: GET
- **input**:
   - **쿼리 파라미터**
      - id: 조회하고자하는 항로표지 ID
   - **Body(JSON)**
      - `{ type: [prediction 종류 리스트] }`
- **return**:
```
{
   {type명}: {type content},
   ...
}
```
- **기능**: DB의 **"Prediction_Logs"** 테이블을 조회하는 API. 명시한 항로표지의 가장 최근의 예측 정보를 조회한다. 전달된 type들의 content를 반환한다.

### 예측 로그 조회(범위)
- **URL**: `/beacon/predictionInfo/range?id={항로표지ID}`
- **method**: GET
- **input**:
   - **쿼리 파라미터**
      - id: 조회하고자하는 항로표지 ID
   - **Body(JSON)**
      - `{ type: [prediction 종류 리스트], start: {구간 시작 시간}, end: {구간 끝 시간} | null }`
- **return**:
```
{
   {type명}: [
      { time: {시간}, content: {type content} },
      ...
   ],
   ...
}
```
- **기능**: DB의 **"Prediction_Logs"** 테이블을 조회하는 API. 명시한 항로표지의 특정한 구간의 예측 정보를 조회한다. 특정한 시간 범위의 type의 content를 시간순으로 구성하여 반환한다. input JSON의 end가 null인 경우에는 명시한 시작 시간부터 지금까지의 결과를 조회한다.

### 측정 데이터 조회
- **URL**: `/beacon/sensor?id={항로표지ID}`
- **method**: GET
- **input**:
   - **쿼리 파라미터**
      - id: 조회하고자하는 항로표지 ID
   - **Body(JSON)**
      - `{ column: {원하는 측정 데이터 종류}, start: {구간 시작 시간}, end: {구간 끝 시간} | null }`
- **return**:
```
[
   { time: {시간}, content: {type content} },
   ...
]
```
- **기능**: DB의 **"Sensor_Data"** 테이블을 조회하는 API. 명시한 항로표지의 특정한 구간의 센서 측정값을 조회한다. 명시한 칼럼의 특정한 시간 범위의 값을 시간순으로 구성하여 반환한다. input JSON의 end가 null인 경우에는 명시한 시작 시간부터 지금까지의 결과를 조회한다.