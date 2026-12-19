---
layout: default
title: Blog
---

## Blog

Notes, updates, and thoughts from my research and teaching.

{% for post in site.posts %}
* **{{ post.date | date: "%b %-d, %Y" }}** — [{{ post.title }}]({{ post.url | relative_url }})
{% endfor %}
