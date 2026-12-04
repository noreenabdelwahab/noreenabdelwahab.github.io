---
title: "News & Announcements"
permalink: /news/
layout: single
author_profile: true
---

{% assign news_posts = site.posts
   | where_exp: "post", "post.tags contains 'news'"
   | sort: "date"
   | reverse %}

<table style="border: none;">
{% for post in news_posts %}
<tr style="border: none;">
<td style="width: 110px; white-space: nowrap; vertical-align: top; border: none;">
  <strong>{{ post.date | date: "%b %Y" }}</strong>
</td>
<td style="vertical-align: top; border: none;">
  {{ post.excerpt }}
</td>
</tr>
{% endfor %}
</table>
