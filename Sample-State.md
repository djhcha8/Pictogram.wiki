# Sample State
```
{
entities: {
  users: {
    1: {
      id: 1,
      username: "test1"
      profile_pic_id: 3
      personal_quote: "this is a test user"
      post_ids: [1, 2, 3]
      },
    }

  posts: {
    1: {
       id: 1
       user_id: 1
       image: "url"
       caption: "witty caption goes here"
       comment_ids: [1, 2, 3, 4]
       post_liker_ids: [1, 3, 5, 10]
       },
    }

  comments: {
    1: {
       id: 1
       user_id: 1
       body: "witty comment goes here"
       comment_liker_ids: [4, 5]
       },
    }
  }

errors: {
  login: ["Invalid username or password"]
  newPost: ["All required fields must be completed"]
  newComment: ["Body cannot be empty"]
  }

session: {
  user_id: 1
  username: "test1"
  profile_pic:  3
  }
}
```