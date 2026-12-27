---
layout: default
---
<div class="block">
  <img src="{{ '/assets/images/home-1.jpg' | relative_url }}" alt="">
  <p>about me: <br>Phương Dung <br>☆2007 <br>☆aquarius <br>☆intj-t <br>☆yellow </p>
</div>

<div class="block reverse">
  <img src="{{ '/assets/images/home-2.jpg' | relative_url }}" alt="">
  <p>about this blog: <br>a notebook for my 20s <br>and #fakeittillyoumakeit </p>
</div>

## Bài viết mới nhất
<ul>
{% for post in site.posts limit:3 %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a> · {{ post.date | date: "%d/%m/%Y" }}</li>
{% endfor %}
</ul>
