```
Hashtag = {
  created_at: String (date representation; required),
  id: String (uuid4; required),
  name: String (url; required),
  more: TagMore,
  post_count: Number (required),
  updated_at: String (date representation; required)
}
```
```
TagMore = {
  description: String,
  head_pic: Attachment,
  last_editor: String (uuid4)
}
```
```
Attachment = {
  attachment_id: String (required),
  url: String (url; required)
}
```