**API Endpoints**

|Endpoint|Type|Request Parameters|Response Parameters|
|--|--|--|--|
|/posts/category/:CATEGORY|GET||<pre>{<br>"posts" :<br>  [postID(integer) :<br>    {<br>      "author":name,<br>      "category":category,<br>      "img":url,<br>      "previewText":text,<br>      "url":url <br>    },...<br>  ]<br>}</pre>|
|/posts/author/:AUTHOR|GET||<pre>{<br>"posts" :<br>  [postID(integer) :<br>    {<br>      "author":name,<br>      "category":category,<br>      "img":url,<br>      "previewText":text,<br>      "url":url <br>    },...<br>  ]<br>}</pre>|
|/posts/:SLUG|GET||<pre>{<br>"posts" :<br>  [postID(integer) :<br>    {<br>      "author":name,<br>      "category":category,<br>      "img":url,<br>      "previewText":text,<br>      "url":url <br>    }<br>  ]<br>}</pre>|