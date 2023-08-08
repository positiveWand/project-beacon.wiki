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
- 기능: 전달된 양식(아이디, 비밀번호)을 이용해 회원 테이블에 사용자가 존재하는지 확인. 만약 존재한다면 사용자의 ID와 함께 `true`를 반환. 만약 존재하지 않는다면 `result: false`를 반환
