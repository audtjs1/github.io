---
layout: page
title: "전체 카테고리 목록"
permalink: /categories/
---

{% for category in site.categorises %}
    <h3>{{ category[0] }} ({{ category[1].size}}rodml rmf)</h3>

    <ul>
     {% for post in category[1] %}
     <li>
      <a href="{{ post.url }}"> {{ post.title}}</a>
      <li>
      {% endfor %}
    </ul>
{% endfor %}
