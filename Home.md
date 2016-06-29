Welcome to the mediavrog.github.io wiki!

## How to comment

Go to a page and click the edit icon. Then, add your comment to the _end_ of the comments front matter array and create a PR. If you're nice, you also tag the pr with the label `comment`. Cheers

```
---
layout: single
title: ...
...
comments: true
comment_list:
    - date: 2016-05-14 06:05:33
      name: "Maik"
      message: "First"
      url: "http://mediavrog.net"
    - date: 2016-05-14 07:05:33
      name: "You"
      message: "Second!"
      url: "http://www.zombo.com/"
---
[content of the post here]
```