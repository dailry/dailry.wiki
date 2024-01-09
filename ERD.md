![dailryERD](https://github.com/Da-ily/dailry/assets/43875264/7adbeeab-f586-49de-b2f1-f366416de8b0)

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

Table dailry {
  id bigint [primary key]
  memberId bigint [ref: > member.id]
}

Table page {
  id bigint [primary key]
  dailryID bigint [ref: > dailry.id]
  background varchar(255)
  pageData JSON
}

Table post {
  id bingint [primary key]
  memberId bigint [ref: > member.id]
  content text
  imageURL varchar(255)
  postDate datetime(6)
}

Table like {
  id bingint [primary key]
  memberId bigint [ref: > member.id]
  postID bigint [ref: > post.id]
  likeDate datetime(6)
}

Table comment {
  id bingint [primary key]
    postID bigint [ref: > post.id]
  memberId bigint [ref: > member.id]
  content text
  likeDate datetime(6)
}
```