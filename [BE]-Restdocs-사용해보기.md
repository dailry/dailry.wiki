보통 문서화를 위해 Swagger와 restdocs 중에 많이 고민을 하는데요. 다음과 같은 이유로 저희는 Restdocs 를 선택했습니다.

1. Restdocs를 이용하면 온전하게 테스트가 된 API만 문서화할 수 있다는 장점이 있습니다. <br> 
2. Controller에 작성한 어노테이션으로 문서화를 하는 Swagger 와는 달리 Restdocs는 테스트 패키지에서 작성한 코드를 바탕으로 문서화를 하기 때문에 운영 코드에 침투 당할 일이 없습니다. 

~그런데 설정하다보니 스웨거가 그리워 지더라구요...~

---

## Restdocs 작동 과정

1. 작성된 테스트 코드를 바탕으로 snippet 을생성 (snippet은 문서화에 필요한 조각이라고 이해하시면 될 것 같습니다)

<br>
보통 컨트롤러 계층에서 mockMvc를 이용해 테스트코드를 작성하면 Http 요청에 관한 정보들(API Endpoint, 요청데이터)을 넣는데요. <br>
Restdocs는 이 정보를 이용해서 6가지 기본 스니펫을 생성합니다. <br>

![image](https://github.com/Da-ily/Da-ily/assets/129571789/70482cb9-90d6-4762-b6d5-1391ff41c8cc)

위의 기본 스니펫 중에서 저희 API문서를 만드는데 사용한 스니펫은 **http-request.adoc, http-response.adoc** 을 사용했습니다. <br>

해당 스니펫 예시를 보면 다음과 같습니다.

**http-request.adoc** <br>

![image](https://github.com/Da-ily/Da-ily/assets/129571789/76d8482a-0167-41fa-8de5-20053c602839)

**http-response.adoc** <br>

![image](https://github.com/Da-ily/Da-ily/assets/129571789/db72e7a2-6aa1-4eea-9684-c09c345b61a8)
