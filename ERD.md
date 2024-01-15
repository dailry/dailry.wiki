![dailryERD)](https://github.com/dailry/dailry/assets/43875264/365dcc96-093b-48b2-bfcb-0653a036fc20)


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
  title varchar(255)
  createdDate datetime(6)
}

Table page {
  id bigint [primary key]
  dailryID bigint [ref: > dailry.id]
  background varchar(255)
  createdDate datetime(6)
  pageData JSON
}

Table post {
  id bingint [primary key]
  memberId bigint [ref: > member.id]
  content text
  imageURL varchar(255)
  createdDate datetime(6)
}

Table like {
  id bingint [primary key]
  memberId bigint [ref: > member.id]
  postID bigint [ref: > post.id]
}

Table comment {
  id bingint [primary key]
  postID bigint [ref: > post.id]
  memberId bigint [ref: > member.id]
  content text
  createdDate datetime(6)
}
```