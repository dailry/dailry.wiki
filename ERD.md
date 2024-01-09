![Untitled (4)](https://github.com/Da-ily/Da-ily/assets/43875264/3a0850be-6134-41f1-b2e4-b1411435d52f)

```
// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs

Table member {
  id bigint [primary key]
  username varchar(255)
  password varchar(255)
  nickname varchar(255)
  email varchar(255)
  role enum('ROLE_MEMBER', 'ROLE_ADMIN')
  socialId varchar(255)
  SocialType enum('GOOGLE', 'KAKAO')
  createdDate datetime(6)
  updatedDate datetime(6)
}

Table daily {
  id bigint [primary key]
  memberId bigint [ref: > member.id]
}

Table page {
  pageId bigint [primary key]
  dailyID bigint [ref: > daily.id]
  background varchar(255)
  pageData JSON
}

Table post {
  postID bingint [primary key]
  memberId bigint [ref: > member.id]
  content text
  imageURL varchar(255)
  postDate datetime(6)
}

Table like {
  likeID bingint [primary key]
  memberId bigint [ref: > member.id]
  postID bigint [ref: > post.postID]
  likeDate datetime(6)
}

Table comment {
  commentID bingint [primary key]
  memberId bigint [ref: > member.id]
  postID bigint [ref: > post.postID]
  content text
  likeDate datetime(6)
}

```