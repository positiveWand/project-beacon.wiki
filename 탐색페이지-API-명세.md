# 탐색 페이지 관련 API

## 항로표지 목록
- **URL**: `/beacon/all`
- **method**: GET
- **input**: 없음
- **return**:
`
{
   beacons: Beacon[]
}
`
- **기능**: 탐색페이지에서 사용될 Beacon타입의 객체 목록을 리스트 형태로 반환.

## 즐겨찾기 목록
- **URL**: `/beacon/favorites/all`
- **method**: GET
- **input**: 없음
- **return**:
`
{
   favorites: string[]
} | null
`
- **기능**: 현재 세션의 사용자의 즐겨찾기한 항로표지들의 ID 목록을 반환한다. 사용자가 로그인되어있지 않다면 `null`을 반환한다.

## 즐겨찾기 확인
- **URL**: `/beacon/favorites?id={항로표지ID}`
- **method**: GET
- **input**: 쿼리 파라미터 id - 원하는 항로표지 ID
- **return**:
`
true | false
`
- **기능**: 전달된 ID의 항로표지가 현재 세션의 사용자의 즐겨찾기 목록 포함 여부를 반환한다.

## 즐겨찾기 추가
- **URL**: `/beacon/favorites`
- **method**: POST
- **input**:
`
{
   beacon_id: {즐겨찾기에 추가할 항로표지 ID}
}
`
- **return**: `true | false`
- **기능**: 현재 세션의 사용자의 즐겨찾기 목록에 명시한 항로표지를 추가한다. 추가에 성공할 경우 `true`를 반환. 추가에 실패하거나 사용자가 로그인되어있지 않을 경우 false 반환.

## 즐겨찾기 삭제
- **URL**: `/beacon/favorites`
- **method**: DELETE
- **input**:
`
{
   beacon_id: {즐겨찾기에서 삭제할 항로표지 ID}
}
`
- **return**: `true | false`
- **기능**: 현재 세션의 사용자의 즐겨찾기 목록에서 명시한 항로표지를 삭제한다. 삭제에 성공할 경우 `true`를 반환. 삭제에 실패하거나 사용자가 로그인되어있지 않을 경우 `false` 반환.