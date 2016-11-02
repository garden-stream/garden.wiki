# PostObject

    {
      contentType: string,
      content: string,
    }

# UserObject

    {
      username: string,
      following: [string],
      followers: [string],
      posts: [PostObject]
    }