---
layout: default
---
## Bài viết mới nhất
<ul>
{% for post in site.posts limit:5 %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a> · {{ post.date | date: "%d/%m/%Y" }}</li>
{% endfor %}
</ul>
