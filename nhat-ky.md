---
layout: default
title: random-stuff
permalink: /nhat-ky/
---
<ul>
{% for post in site.categories['nhat-ky'] %}
  <li>{{ post.date | date: "%d/%m/%Y" }}: <a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>
