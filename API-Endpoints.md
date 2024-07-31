**API Endpoints**

|Endpoint|Type|Request Parameters|Response Parameters|
|--|--|--|--|
|/posts/:CATEGORY|GET||```json
{"posts" : 
  [postID(integer) :
    { "img":url, "previewText" : text, "url":url }
  ]
}```|