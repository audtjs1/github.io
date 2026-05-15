---
layout: page
title: "Python 카테고리 글 목록"
peraklink: /category/python/
---

# Phython 관련 글 모음

<ul>
    {% for post in site.categories.Phython %}
     <li>
      <a href="{{ post.url }}">{{ post.title }}</a>
      <span>({{ post.date | date: "%Y년 %m월 %d일" }})</span>
    </li>
    {% endfor %}
</ul>