# 회원가입/로그인 기능 API 명세

## 회원가입 요청

- **URL**: `/signup/post`
- **method**: POST
- **input**:
`
{
   id: {사용자 ID},
   password: {비밀번호},
   email: {이메일}
}
`
- **return**:
`
{
   result: True | False,
   message: {응답메시지} | null
}
`
- **기능**: 전달된 양식(아이디, 비밀번호, 이메일)을 기반으로 새로운 회원을 회원 테이블에 추가한다.

## 로그인 요청

- **URL**: `/login/post`
- **method**: POST
- **input**:
`
{
   id: {사용자 ID},
   password: {비밀번호}
}
`
- **return**:
`
{
   id: {사용자 ID} | null,
   result: true | false
}
`
- **기능**: 전달된 양식(아이디, 비밀번호)을 이용해 회원 테이블에 사용자가 존재하는지 확인. 만약 존재한다면 현재 세션에서 사용자를 로그인되어있는 상태로 바꾸고 사용자의 ID와 함께 `true`를 반환. 만약 존재하지 않는다면 `result: false`를 반환.

## 로그아웃 요청

- **URL**: `/logout/post`
- **method**: POST
- **input**: 없음
- **return**:
`
{
   result: true | false
}
`
- **기능**: 현재 세션에서 로그인되어있는 사용자 로그아웃. 현재 세션에서 사용자를 로그아웃 시키고 성공할 경우 `true`, 실패할 경우 `false`를 반환한다.

## 로그인 세션 확인

- **URL**: `/login/check`
- **method**: GET
- **input**: 없음
- **return**:
`
{
   id: {사용자 ID} | null,
   result: true | false
}
`
- **기능**: 현재 세션에서 사용자가 로그인되어있는지 확인. 로그인이 되어있다면 사용자 ID와 함께 `true` 반환, 로그인이 되어있지 않다면 `false` 반환.
