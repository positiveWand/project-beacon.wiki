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
`
{
   basicInfo: {항로표지 기본 정보},
   featureInfo: {항로표지 장비 정보},
   inspectionInfo: {항로표지 정비 정보},
   signalInfo: {항로표지 신호수신 정보},
   predictionInfo: {항로표지 예측 정보}
}
`
- **기능**: 전달된 ID에 해당하는 항로표지의 상세정보를 반환한다. 각 항목의 정보 형식은 다음과 같다.
   - 항로표지 기본 정보: 항로표지 테이블의 칼럼을 키값으로 갖는 JSON 객체
   - 항로표지 장비 정보: 항로표지에 존재하는 장비(beacon, rtu, storagebattery, landmark, solarbattery...)별로 각 장비의 설치 이력을 리스트 형태로 가지는 JSON 객체, 기본적으로 설치 일자를 기준으로 정렬되고 철거되지 않은 장비는 예외적으로 리스트의 맨 앞에 위치한다
      - 장비 테이블 이력에 설치된 상비가 beacon, rtu인 경우 아래와 같은 형태를 가진다
      - ex) `{beacon: [장비 테이블 이력...], rtu: [장비 테이블 이력...]}`
   - 항로표지 정비 정보: DB 내에 저장된 정비 이력을 리스트로 가진다, 정비 시작 일자를 기준으로 정렬한다.
   - 항로표지 신호수신 정보: DB에 저장된 항로표지 측정 데이터로부터 데이터 수신 여부 현황을 파악하여 장비별로 true | false 형태로 표현
   - 항로표지 예측 정보: 추후 결정
```
{
   basicInfo: {
      beacon_id: {항로표지 식별자},
      beacon_name: {항로표지 이름},
      beacon_type: {항로표지 종류},
      beacon_lat: {항로표지 위도},
      beacon_lng: {항로표지 경도},
      beacon_group: {항로표지 소유},
      beacon_purpose: {항로표지 설치목적},
      beacon_office: {항로표지 관할청},
      beacon_installDate: {항로표지 설치일자},
      beacon_color: {항로표지 색깔},
      beacon_lightColor: {항로표지 등색깔},
      beacon_lightCharacteristic: {항로표지 등질},
      beacon_lightSignalPeriod: {항로표지 등주기}
   },
   featureInfo: {
      rtu: [{
         feature_id: {장비 ID},
         beacon_id:  {장비가 장착되는 표지 ID},
         feature_installDate: {장비 설치 일자},
         feature_uninstallDate: {장비 철거 일자}
      }...],
      ...
   },
   inspectionInfo: [{
      inspection_id: {장비 ID},
      beacon_id:  {장비가 장착되는 표지 ID},
      inspection_purpose: {장비 종류},
      feature_installDate: {장비 설치 일자},
      feature_uninstallDate: {장비 철거 일자}
   }...],
   signalInfo: {
      미정
   },
   predictionInfo: {
      미정
   }
}
```