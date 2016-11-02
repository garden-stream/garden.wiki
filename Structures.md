# PostObject
```javascript
    {
      contentType: string,
      content: string,
      author_id: mongoose.Schema.Types.ObjectId
    }
```
# UserObject
```javascript
    {
      username: string,
      following: [string],
      followers: [string]
    }
```