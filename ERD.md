![dailryERD](https://github.com/dailry/dailry/assets/43875264/4a706d1f-87b2-49e0-abd4-82be21f045da)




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
  social_id varchar(255)
  social_type enum('GOOGLE', 'KAKAO')
  created_time datetime(6)
  updated_time datetime(6)
}

Table dailry {
  id bigint [primary key]
  member_id bigint [ref: > member.id]
  title varchar(255)
  created_time datetime(6)
  updated_time datetime(6)
}

Table page {
  id bigint [primary key]
  dailry_id bigint [ref: > dailry.id]
  background varchar(255)
  pageData JSON
  created_time datetime(6)
  updated_time datetime(6)
}

Table post {
  id bingint [primary key]
  member_id bigint [ref: > member.id]
  content text
  page_image varchar(255)
  created_time datetime(6)
  updated_time datetime(6)
}

Table postlike {
  id bingint [primary key]
  member_id bigint [ref: > member.id]
  post_id bigint [ref: > post.id]
  created_time datetime(6)
  updated_time datetime(6)
}

Table postcomment {
  id bingint [primary key]
  post_id bigint [ref: > post.id]
  member_id bigint [ref: > member.id]
  content text
  created_time datetime(6)
  updated_time datetime(6)
}
```