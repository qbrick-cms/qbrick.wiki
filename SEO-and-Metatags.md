## Use the `page_title` attribute in your app

Qbrick::Pages will provide a `%title` tag containing its `page_title`
(or the required `title`if no title is present). Simply yield for
`:head` in your `application.html` to use it.

```haml
%head
  = yield(:head)
```