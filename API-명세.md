- API 명세서를 적는 곳 입니다
- 일단은 여기에 작성하고, 프로젝트가 어느 정도 진행 되면 Swagger나 SpringRestdocs와 같은 API 관리 도구를 사용할 예정입니다.

---

# 멤버

### 회원 가입
### POST (/member/register)

**[ Request ]**
```
{
  "loginId":"회원 가입 로그인 아이디"
  "password":"회원 가입 비밀번호"
  "nickname":"회원 가입시 등록할 닉네임"
}
```
선택 파라미터 (필수X)
- nickname
***


**[ Response]**

### 아이디 중복 여부
### GET (/member/check-login-id)

**[ Request ]**

```
{
  "loginId":"중복체크할 아이디"
}

**[ Response]**
```


### 닉네임 중복 여부(/member/check-nickname)

**[ Request ]**


**[ Response]**

`_****_`