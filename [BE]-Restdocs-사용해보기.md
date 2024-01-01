보통 문서화를 위해 Swagger와 restdocs 중에 많이 고민을 하는데요. 다음과 같은 이유로 저희는 Restdocs 를 선택했습니다.

1. Restdocs를 이용하면 온전하게 테스트가 된 API만 문서화할 수 있다는 장점이 있습니다. <br> 
2. Controller에 작성한 어노테이션으로 문서화를 하는 Swagger 와는 달리 Restdocs는 테스트 패키지에서 작성한 코드를 바탕으로 문서화를 하기 때문에 운영 코드에 침투 당할 일이 없습니다. 
3. Swagger와 Restdocs의 장점만 취해서 사용하기도 하는데, Swagger 보다는 Restdocs를 사용했을 때 Swagger + Restdocs 조합으로 넘어가기가 더 수월해 보였습니다.
~그런데 설정하다보니 스웨거가 그리워 지더라구요...~

---

## Restdocs 작동 과정

1. 테스트 코드를 바탕으로 snippet생성 (**snippet은 문서화에 필요한 조각**이라고 이해하시면 될 것 같습니다)
2. 생성된 snippet들로 Asciidoctor파일을 작성. (저희가 작성해야 합니다)
3. Asciidoctor 파일을 바탕으로 HTML파일 생성 (처음에는 build/docs/asciidocs/ 경로에 생성됩니다.)
4. 생성된 HTML파일을 resources/static/docs 에 복사 (요렇게 하면 localhost:8080/docs/[파일이름].html 경로에서 접속할 수 있습니다)

(Asciidoctor 파일은 단순히 HTML파일을 만드는데 필요한 것으로 이해하면 될 것 같습니다. 마크다운 비슷하게 사용되는 것 같네요)

# 사용법


## 1. 스니펫 생성하기

<br>
보통 컨트롤러 계층에서 mockMvc를 이용해 테스트코드를 작성하면 Http 요청에 관한 정보들(API Endpoint, 요청데이터)을 넣는데요.
Restdocs는 이 정보를 이용해서 6가지 기본 스니펫을 생성합니다. <br>

![image](https://github.com/Da-ily/Da-ily/assets/129571789/70482cb9-90d6-4762-b6d5-1391ff41c8cc)

위의 기본 스니펫 중에서 저희 API문서를 만드는데 사용한 스니펫은 **http-request.adoc, http-response.adoc** 을 사용했습니다. <br>
(나머지는 안 예쁩니다)

해당 스니펫 예시를 보면 다음과 같습니다.

**http-request.adoc** <br>

![image](https://github.com/Da-ily/Da-ily/assets/129571789/76d8482a-0167-41fa-8de5-20053c602839)

**http-response.adoc** <br>

![image](https://github.com/Da-ily/Da-ily/assets/129571789/db72e7a2-6aa1-4eea-9684-c09c345b61a8)

하지만 이 두 가지 스니펫 만으로는 입력 데이터의 설명이나, 타입 정보, 필수 여부 등을 표시하지 못하는데요. <br>
그래서 아래와 같이 테스트 코드를 작성해서 request-fields.adoc, response-fields.adoc 스니펫을 만들어 줍시다.

```java
        //restdocs 문서화 코드
        joinActions.andDo(document("회원가입",
                requestFields(
                        fieldWithPath("username").type(STRING).description("아이디"),
                        fieldWithPath("password").type(STRING).description("비밀번호"),
                        fieldWithPath("nickname").type(STRING).description("닉네임").optional()
                ),
                responseFields(
                        fieldWithPath("id").type(NUMBER).description("회원 식별 id"),
                        fieldWithPath("username").type(STRING).description("아이디"),
                        fieldWithPath("nickname").type(STRING).description("닉네임"),
                        fieldWithPath("email").type(STRING).description("이메일").optional()
                )
        ));
```

해당 스니펫은 아래와 같이 생겼습니다. 이 외에도 query-parameters.adoc 스니펫도 있는데 비슷해서 넘어가도록 하겠습니다. <br>
**request-fields.adoc** <br>

![image](https://github.com/Da-ily/Da-ily/assets/129571789/b7940f4c-8ea9-43b3-bcd7-a56f51725112)


**response-fields.adoc** <br>

![image](https://github.com/Da-ily/Da-ily/assets/129571789/3bd613f7-8c96-45e3-a324-163a819337ed)

요렇게 생성된 스니펫들은 build/generated-snippets/[폴더] 에서 찾아볼 수 있습니다. <br>

![image](https://github.com/Da-ily/Da-ily/assets/129571789/4a3cc9eb-0a66-4a4b-aac7-704a298f653c)

**(폴더의 이름은 document 메서드에서 지정한 이름으로 만들어집니다.)**

## 2. AsciiDoctor파일 작성하기

이제 src/docs/asciidoc 폴더에서 .adoc 파일을 작성합니다. <br>
이 부분은 사실 생성된 스니펫들을 include 해주는 작업이 대부분이라 쉽습니다. <br>
**인텔리제이에서 asciidoc 플러그인이 있다고 설치하라고 하는데, 미리보기가 가능해서 설치하면 훨씬 편합니다.**

예시

![image](https://github.com/Da-ily/Da-ily/assets/129571789/15752913-3257-4f2e-b3ec-ec98a1c29260)


## 3. Asciidoctor 파일을 바탕으로 HTML파일 생성

이제 작성한 .adoc 파일을 바탕으로 HTML파일을 만들어야 하는데요. 
HTML 파일을 생성하기 위해서는 Gradle로 빌드를 해주면 됩니다.

![image](https://github.com/Da-ily/Da-ily/assets/129571789/6a05903d-2c2a-41bf-8cfe-619526719b67)

Spring RestDocs를 도입하기 위해서 build.gradle에 많은 내용이 추가되었는데요.
(자세한 내용은 [여기](https://docs.spring.io/spring-restdocs/docs/current/reference/htmlsingle/#getting-started-build-configuration)에서 확인할 수 있습니다.)

build.gradle에 추가된 스크립트를 살펴보면 test코드 실행 이후 asciidoctor task가 수행되는데, 이 때 HTML파일이 생성됩니다.

```gradle
asciidoctor { 
	inputs.dir snippetsDir 
	configurations 'asciidoctorExt' 
	dependsOn test  // test작업 이후에 실행
}
```

다만 이 때 생성되는 HTML 파일은 build/docs/asciidoc 경로에 생성됩니다. <br>
저희는 해당 문서를 클라이언트에게 제공하기 위해서 reosurces/static 경로로 복사를 해야 하는데요. <br>
그러기 위해서 공식 문서에서는 build.gradle에 아래의 스크립트를 추가하라고 나와있습니다. [(참고)](https://docs.spring.io/spring-restdocs/docs/current/reference/htmlsingle/#getting-started-build-configuration-packaging-the-documentation)

```gradle
bootJar {
	dependsOn asciidoctor 
	from ("${asciidoctor.outputDir}/html5") { 
		into 'static/docs'
	}
}
```

**그런데 이게 동작을 안 해요.** 몇 시간을 삽질을 해도, 동작을 안 해서 그냥 copy해주는 스크립트를 작성했습니다. <br>
![image](https://github.com/Da-ily/Da-ily/assets/129571789/08466164-8ebe-4ca9-9e2e-ad5f010207fb)

**그런데 이조차도 완벽하게 작동을 안 하는데요.** <br>
build 폴더를 완전히 지우고 resources/static 경로의 폴더를 모두 지운 다음에 빌드를 하면 Copy가 이루어지지 않습니다. <br>
의심되는 것은 build작업 중에 copy를 하는 task가 실행되지 않은 채 남아있는 것 같다는 생각이 듭니다. <br>

그래서인지 두 번째 빌드를 할 때 copy가 이루어집니다. <br>
혹은 resources/static 폴더를 지우지 않고 하면 잘 작동되는 것 같기는 한데.. 조금은 불안한 요소가 있다는 점을 알아주세요

**권장 드리는 바는 로컬에서 빌드를 한 후, 실행을 해서 문서에 변경 사항이 반영되었는지 체크하고 PR을 해주세요!!!**

# Custom 요소들

## 스니펫 커스텀
test/resources/org/springframework/restdocs/templates 경로에 가서 스니펫을 커스텀 할 수 있습니다.

예시
```
|===
|필드명|타입|필수값|설명

{{#fields}}
|{{#tableCellContent}}`+{{path}}+`{{/tableCellContent}}
|{{#tableCellContent}}`+{{type}}+`{{/tableCellContent}}
|{{#tableCellContent}}{{^optional}}true{{/optional}}{{/tableCellContent}}
|{{#tableCellContent}}{{description}}{{/tableCellContent}}
{{/fields}}

|===
```

머스타치 문법이라는데 정말 어지럽네요.. 해당 템플릿은 [여기](https://github.com/hojinDev/restdocs-sample) 에서 가져왔습니다. <br>
정말 감사드립니다 귀인분.. 아래 테코블로그의 작성자이십니다. 

[Spring Rest Docs 적용](https://techblog.woowahan.com/2597/) <br>
[Spring REST Docs에 날개를](https://techblog.woowahan.com/2678/)

## 요청, 응답값 전처리하기

http-request.adoc 스니펫이랑 http-response.adoc 스니펫은 한 번 전처리를 해주지 않고 그대로 출력하면 정말 지저분한데요
해당 작업을 testutil/document/RestDocsUtil 클래스에서 수행했습니다.

전 처리 하기 이전의 http-response 스니펫 <br>

![image](https://github.com/Da-ily/Da-ily/assets/129571789/2541c517-0eb5-448b-93d7-fa1e3b4d8b85)


RestDocsUtil 클래스에 가면 customRequestPreprocessor()메서드와 customResponsePreprocessor()메서드가 있습니다. <br>
메서드 내용을 보면 알 수 있듯이 필요 없는 헤더를 제거해주는 전처리 메서드입니다.

```java
    // 이런식으로 필요없는 헤더들은 지워줍니다.
    private static OperationResponsePreprocessor customResponsePreprocessor() {
        return preprocessResponse(modifyHeaders().remove("Vary")
                        .remove("Content-Length")
                        .remove("X-Content-Type-Options")
                        .remove("X-XSS-Protection")
                        .remove("Cache-Control")
                        .remove("Pragma")
                        .remove("Expires")
                        .remove("X-Frame-Options"),
                prettyPrint()); // json을 예쁘게 출력해줌
    }
```
<br>
그리고 원래는 다음과 같이 document메서드 안에 전처리 함수를 넣어야 하는데요. <br>

```java
        joinActions.andDo(MockMvcRestDocumentation.document("회원가입",
                customRequestPreprocessor(),                // 이렇게 넣어야 해요
                customResponsePreprocessor(),               // 이렇게 넣어야 해요 
                requestFields(
                        fieldWithPath("username").type(STRING).description("아이디"),
                        fieldWithPath("password").type(STRING).description("비밀번호"),
                        fieldWithPath("nickname").type(STRING).description("닉네임").optional()
                ),
                responseFields(
                        fieldWithPath("id").type(NUMBER).description("회원 식별 id"),
                        fieldWithPath("username").type(STRING).description("아이디"),
                        fieldWithPath("nickname").type(STRING).description("닉네임"),
                        fieldWithPath("email").type(STRING).description("이메일").optional()
                )
        ));
```

Restdocs 작업을 할 때 마다 이것을 계속 넣어주는 것도 불편하다고 생각되어 RestDocsUtil 클래스에 document 메서드를 만들었습니다.
기존의 document 메서드를 한번 wrapping하고, 전처리 함수를 넣어줍니다.


```java
    public static RestDocumentationResultHandler document(String identifier, Snippet... snippets) {
        return MockMvcRestDocumentation.document(
                identifier,
                customRequestPreprocessor(),
                customResponsePreprocessor(),
                snippets);
    }
```

**앞으로 Restdocs 코드 작성하실 때에는 기존의 MockMvcRestDocument.document가 아닌 위의 메서드를 사용해 주세요!!**


## csrf

스프링 시큐리티 때문에 컨트롤러에서 mockMvc테스트를 할 때마다, .with(csrf())를 넣어줬어야 했는데요 <br>

예시

```java
        ResultActions joinActions = mockMvc.perform(post("/api/member/join")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(joinDTO))
                .with(csrf())
        );
```

이렇게 작성하면 아래와 같이 http-request 스니펫에 임의의 csrf토큰 정보가 들어갑니다.

![image](https://github.com/Da-ily/Da-ily/assets/129571789/0bcefe06-b3f4-4973-b669-769f484a6426)

저 csrf 토큰 때문에 굉장히 지저분해지는 것을 알 수 있는데요.

이것을 지우기 위해서 csrf토큰을 쿼리 파라미터 형식이 아닌 header에 넣어주도록 했습니다. 

```java
        ResultActions joinActions = mockMvc.perform(post("/api/member/join")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(joinDTO))
                .with(csrf().asHeader())                       // 요부분
        );
```

이렇게 헤더에 넣었으면, request를 전처리 할 때 삭제해주면 됩니다. 
```java
    public static OperationRequestPreprocessor customRequestPreprocessor() {
        return preprocessRequest(
                modifyHeaders()
                        .remove("Content-Length")
                        .remove("X-CSRF-TOKEN") //csrf 헤더 삭제하기
                        .remove("Host"),
                prettyPrint());
    }
```



**결론 : 앞으로 .with(csrf().asHeader())로 작성해 주세요!!**
