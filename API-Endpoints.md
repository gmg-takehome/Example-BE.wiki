**API Endpoints**

|Endpoint|Type|Request Parameters|Response Parameters|Description|
|--|--|--|--|--|
|/posts/category/:CATEGORY|GET||<pre>{<br>"posts" :<br>  [postID(integer) :<br>    {<br>      "author":name,<br>      "category":category,<br>      "img":url,<br>      "previewText":text,<br>      "url":url <br>    },...<br>  ]<br>}</pre>|Returns all posts of a single category|
|/posts/author/:AUTHOR|GET||<pre>{<br>"posts" :<br>  [postID(integer) :<br>    {<br>      "author":name,<br>      "category":category,<br>      "img":url,<br>      "previewText":text,<br>      "url":url <br>    },...<br>  ]<br>}</pre>|Returns all posts of a single category|
|/posts/:SLUG|GET||<pre>{<br>"post" :<br>  {<br>    "author":name,<br>    "category":category,<br>    "img":url,<br>    "text":text,<br>    "url":url<br>  }<br>}</pre>|Returns a single post. This is my understanding based on the spec, but perhaps this should just be a page navigation? Something I would clarify through discussion. Still useful in a SPA|
|/posts/drafts|GET|`{"token":JWT}`|<pre>{<br>"posts" :<br>  [postID(integer) :<br>    {<br>      "author":name,<br>      "category":category,<br>      "img":url,<br>      "previewText":text,<br>      "url":url <br>    },...<br>  ]<br>}</pre>|Returns a list of the users drafts|
|/posts/drafts|POST|`{ "token":JWT, "postID":integer }`|<pre>{<br>"posts" :<br>  [postID(integer) :<br>    {<br>      "author":name,<br>      "category":category,<br>      "img":url,<br>      "previewText":text,<br>      "url":url <br>    },...<br>  ]<br>}</pre>|Returns a list of the users drafts|