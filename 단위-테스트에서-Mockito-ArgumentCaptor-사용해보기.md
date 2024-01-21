## 배경

댓글을 생성해서 저장하는 기능을 만들고, 단위 테스트를 작성하려고 했는데

굉장히 애매모호한 문제를 마주하게 되었습니다.

제가 단위 테스트를 작성하려고 한 메서드는 아래와 같았습니다.


**[PostCommentService.java]**

```java
    public PostCommentResponseDTO create(Long writerId, Long postId, PostCommentRequestDTO postCommentRequestDTO) {
        Member writer = memberRepository.findById(writerId).orElseThrow(MemberNotFoundException::new);
        Post findPost = postRepository.findById(postId).orElseThrow(PostNotFoundException::new);

        PostComment postComment = PostComment.builder()
                .commentWriter(writer)
                .post(findPost)
                .content(postCommentRequestDTO.getContent())
                .build();

        PostComment savedPostComment = postCommentRepository.save(postComment);
        return PostCommentResponseDTO.from(savedPostComment);
    }
```

메서드 안의 내용은 간단합니다. 

회원Id 정보를 바탕으로 댓글 작성자를 `memberRepository` 에서 가져오고, 

게시글Id 정보를 바탕으로 게시글을 `postRepository`에서 가져옵니다.

이렇게 가져온 댓글 작성자, 게시글, 그리고 인자로 넘어온 postCommentRequestDTO 에 있는 정보를 이용해서 PostComment 객체를 만들고

 `postCommentRepository.save()` 를 호출해 postComment를 저장합니다. 

그리고 `save()` 메서드의 반환값으로 받은 savedPostComment를 DTO에 싸서 컨트롤러 계층에 내려줍니다.

 ## 무엇을 테스트 해야할까요?

위의 메서드를 보고 테스트 코드를 작성해야 한다면 어떤 것을 테스트하고 싶으신가요?

몇 가지 나열을 해보겠습니다.

1. `memberRepository.findById(writerId)` 가 회원을 제대로 찾아오지 못하면 MemberNotFoundException 이 발생해야 한다.

2. `postRepository.findById(postId)` 가 게시글을 제대로 찾아오지 못하면 PostNotFoundException 이 발생해야 한다.

3. `postCommentRepository.save()` 메서드는 반드시 한 번 호출되어야 한다.

4. `해당 메서드의 create()의 인자로 넘어온 writerId, postId, postCommentRequestDTO 정보에 기반하여 PostCommentResponseDTO가 반환 되는지 확인한다.`

1,2 번은 사실 너무 자명합니다. Optional의 도움으로 하나의 chaning 안에 연결되어서 처리되는 부분이라, 

따로 테스트를 작성할 필요가 없을 것 같습니다. 물론 만들면 보다 견고해 질 수는 있겠지만, 저희의 에너지는 한정적이니까요.

3번의 경우는 테스트할 가치가 있습니다. 해당 메서드는 댓글을 저장하는 메서드인데, 

`postCommentRepository.save()` 메서드가 호출이 되지 않았다면 분명 잘못된 상황입니다. 

이런 상황을 막기 위해서 테스트 코드가 필요합니다. 하지만 3번만 으로는 부족한 느낌이 있습니다.

**4번이 사실 핵심입니다. 메서드를 단위테스트 한다는 것은 입력으로 들어온 파라미터와, 반환값 사이에 연관성을 테스트 해야 합니다.**

여기에서는 이 메서드가 반환하는 PostCommentResponseDTO가 입력으로 들어온 `(Long writerId, Long postId, PostCommentRequestDTO postCommentRequestDTO)` 정보를 

잘 반영해서 반환 하는지 테스트하는 것이 가장 중요해 보입니다.

## 무엇이 문제일까요?

그래서 위의 3, 4번에 관한 단위 테스트 한 번 작성해 봅시다.

우선 계층 별로 격리해서 테스트해야 하는 단위 테스트 특성상 Repository를 Mock으로 받겠습니다.

```java

    @Mock
    MemberRepository memberRepository;

    @Mock
    PostRepository postRepository;

    @Mock
    PostCommentRepository postCommentRepository;

    @InjectMocks
    PostCommentService postCommentService;

```

그리고 repository를 stubbing해서 어떤 값을 반환할 지 지정을 해줍시다.

여기에서는 미리 만들어 놓은 Fixture를 사용하겠습니다.

일반회원1이 작성한 게시글에 일반회원2가 댓글을 다는 시나리오입니다. 

```java
        @Test
        @DisplayName("댓글을 저장할 때, 인자로 넘어온 '게시글_댓글_요청DTO' 에 관련된 정보가 저장되어야 하며, 댓글을 저장하는 메서드는 한 번 실행되어야 한다.")
        void test1() {
            PostComment 댓글 = 일반회원2가_작성한_댓글_to_일반회원1이_작성한_게시글();

            //given
            when(memberRepository.findById(any())).thenReturn(Optional.of(일반회원1()));                               
            when(postRepository.findById(any())).thenReturn(Optional.of(일반회원1이_작성한_게시글()));
            when(postCommentRepository.save(any())).thenReturn(댓글);

            //when
            PostCommentResponseDTO response = postCommentService.create(일반회원2_ID, POST_ID, 게시글_댓글_요청_DTO());

            //then
            verify(postCommentRepository, times(1)).save(any());              //3번 테스트
            assertThat(response.getCommentId()).isEqualTo(댓글.getId());      //4번 테스트
            assertThat(response.getContent()).isEqualTo(댓글.getContent());   //4번 테스트
            assertThat(response.getWriterId()).isEqualTo(댓글.getWriterId()); //4번 테스트
```

혹시 이상한 지점을 눈치 채셨나요? 일단 3번에 관한 테스트는 문제 없이 간단하게 테스트가 되었습니다.

하지만 4번의 경우에는 저희의 목표대로 올바르게 테스트가 되었다고 볼 수 없습니다. 

저희는 메서드의 입력으로 들어오는 파라미터와 반환 값 사이에 연관성을 테스트하고자 하였습니다.

**하지만 위의 assertThat 구문을 보면 메서드의 파라미터인 `(일반회원2_ID, POST_ID, 게시글_댓글_요청_DTO())`는 전혀 사용되고 있지 않습니다.**

이것은 저희가 테스트하고 있는 메서드의 구조때문에 발생한 일인데요.

```java
    public PostCommentResponseDTO create(Long writerId, Long postId, PostCommentRequestDTO postCommentRequestDTO) {
        Member writer = memberRepository.findById(writerId).orElseThrow(MemberNotFoundException::new);
        Post findPost = postRepository.findById(postId).orElseThrow(PostNotFoundException::new);

        PostComment postComment = PostComment.builder()
                .commentWriter(writer)
                .post(findPost)
                .content(postCommentRequestDTO.getContent())
                .build();

        PostComment savedPostComment = postCommentRepository.save(postComment); // 문제의 지점
        return PostCommentResponseDTO.from(savedPostComment); // 문제의 지점
    }
```

마지막쯤에 `postCommentRepository.save(postComment);` 가 반환한 PostComment를 토대로 DTO를 만들어서 컨트롤러에 내려줍니다.

이렇게 하는 이유는 repository에서 저장을 하고 나서야 PostComment의 Id값을 알 수 있기 때문입니다.

하지만 테스트 코드에서는 `postCommentRepository.save()` 를 stubbing해서 사용하고 있기 때문에, 위에있는 가장 중요한 로직을 테스트할 수가 없습니다.

```java
    public PostCommentResponseDTO create(Long writerId, Long postId, PostCommentRequestDTO postCommentRequestDTO) {
        Member writer = memberRepository.findById(writerId).orElseThrow(MemberNotFoundException::new);
        Post findPost = postRepository.findById(postId).orElseThrow(PostNotFoundException::new);

        PostComment postComment = PostComment.builder()
                .commentWriter(writer)
                .post(findPost)
                .content(postCommentRequestDTO.getContent())
                .build();

        PostComment savedPostComment = postCommentRepository.save(postComment); // 문제의 지점
        return PostCommentResponseDTO.from(savedPostComment); // 문제의 지점
    }
```