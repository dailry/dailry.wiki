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

`postCommentRepository.save()` 메서드가 호출이 되지 않았다면 분명 잘못된 상황입니다. 이런 상황을 막기 위해서 테스트 코드가 필요합니다.

하지만 3번만으로는 분명 부족한 느낌이 있습니다.

**4번이 사실 핵심입니다. 메서드를 단위테스트 한다는 것은 입력으로 들어온 파라미터와, 반환값 사이에 연관성을 테스트 해야 합니다.**

여기에서는 이 메서드가 반환하는 PostCommentResponseDTO가 입력으로 들어온 `(Long writerId, Long postId, PostCommentRequestDTO postCommentRequestDTO)` 정보를 

잘 반영해서 반환 하는지 테스트하는 것이 가장 중요해 보입니다.

## 무엇이 문제일까요?

그래서 위의 3, 4번에 관한 단위 테스트 한 번 작성해 봅시다.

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

우선 단위 테스트 특성상 최대한 계층 별로 격리해서 테스트해야 하기에