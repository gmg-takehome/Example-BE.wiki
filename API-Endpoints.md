[Wiki Home](https://github.com/gmg-takehome/Example-BE/wiki)

**API Endpoints**

|Endpoint|Type|Request|Response|Description|
|--|--|--|--|--|
|/posts/category/:CATEGORY|GET||<pre>{<br>"posts" :<br>  [postID(integer) :<br>    {<br>      "author":name,<br>      "category":category,<br>      "img":url,<br>      "previewText":text,<br>      "url":url <br>    },...<br>  ]<br>}</pre>|Returns all posts of a single category|
|/posts/author/:AUTHOR|GET||<pre>{<br>"posts" :<br>  [postID(integer) :<br>    {<br>      "author":name,<br>      "category":category,<br>      "img":url,<br>      "previewText":text,<br>      "url":url <br>    },...<br>  ]<br>}</pre>|Returns all posts of a single category|
|/posts/:SLUG|GET||<pre>{<br>"post" :<br>  {<br>    "author":name,<br>    "category":category,<br>    "img":url,<br>    "text":text,<br>    "url":url<br>  }<br>}</pre>|Returns a single post. This is my understanding based on the spec, but perhaps this should just be a page navigation? Something I would clarify through discussion. Still useful in a SPA|
|/posts/drafts|GET|`{"token":JWT}`|<pre>{<br>"posts" :<br>  [postID(integer) :<br>    {<br>      "author":name,<br>      "category":category,<br>      "img":url,<br>      "previewText":text,<br>      "url":url <br>    },...<br>  ]<br>}</pre>|Returns a list of the users drafts|
|/posts/drafts|POST|<pre>{<br>  "token":JWT,<br>  "postID":integer,<br>  "category":category,<br>  "img":local file path,<br>  "text":text<br>}</pre>|<pre>{success/failure}</pre>|Returns a list of the users drafts|

Some other example endpoints would include:

  - Register
  - Login
  - Publish (from draft to public)

Some examples of error responses:

 - `401` when a user tries to access drafts without being logged in
 - `403` when a user tries to access other users drafts
 - `404` when a resource isn't found