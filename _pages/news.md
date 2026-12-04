---
title: "News & Announcements"
permalink: /news/
layout: single
author_profile: true
---

{% assign news_posts = site.posts
   | where_exp: "post", "post.categories contains 'news'" %}

{% for post in news_posts %}
  <h3>
    <a href="{{ post.url | relative_url }}">
      {{ post.title }}
    </a>
  </h3>

  <p><small>
    {{ post.date | date: "%B %-d, %Y" }}
  </small></p>

  {{ post.excerpt }}

  <hr>
{% endfor %}