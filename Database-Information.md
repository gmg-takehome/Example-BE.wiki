[Wiki Home](https://github.com/gmg-takehome/Example-BE/wiki)

**Schema**

This might not be 100% accurate to the application (since it doesn't really exist) but should give the gist

|*User*|
|--|
|user_id(INT)|
|first_name(VARCHAR255)|
|last_name(VARCHAR255)|
|email(VARCHAR255)|

Can probably set limits on name and email lengths

|*Posts*|
|--|
|post_id(INT)|
|user_id(INT)|
|text(TEXT)|
|img_url(TEXT)|
|category(TINYTEXT)|
|published(INT) 1 or 0| 


These tables would probably also have:
 - Dates for all sorts of things, `account_created`, `last_logged_in`, `published_date`, `last_edited` and so on. They'd have `DATE`, `DATETIME` or `TIMESTAMP` data types.
 - Bunch of other meta info
