**API Endpoints**

|Endpoint|Type|Request Parameters|Response Parameters|
|--|--|--|--|
|/posts/:CATEGORY|GET||```
{"posts" : 
  [postID(integer) :
    { "img":url, "previewText" : text, "url":url }
  ]
}```|