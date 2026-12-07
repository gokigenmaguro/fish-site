---
layout: default
title: フィッシュアナライザー（全話一覧）
permalink: /analyzer/
---

<div class="lead">
各地の海の水中で出会った魚を、ゲームの解析画面のような演出で「解析」するYouTubeショート動画シリーズ「FISH ANALYZER」の全話一覧です。動画はYouTubeチャンネル「<a href="https://www.youtube.com/@gokigenmaguro">ごきげんまぐろの魚図鑑</a>」で公開しています。第1話から順に並べています。あいうえお順索引からも探せます。
</div>

## あいうえお順索引

<div class="lead">
{% assign sorted = site.data.episodes | sort: "name" %}
{% for ep in sorted %}<a href="{{ '/analyzer/ep' | append: ep.num | append: '/' | relative_url }}">{{ ep.name }}</a>{% unless forloop.last %} ／ {% endunless %}{% endfor %}
</div>

## 全話一覧（第1話から）

<div class="grid">
{% for ep in site.data.episodes %}
  <article class="card">
    {% if ep.image %}<a href="{{ '/analyzer/ep' | append: ep.num | append: '/' | relative_url }}"><img src="{{ ep.image | relative_url }}" alt="{{ ep.name }}"></a>{% endif %}
    <span class="num">第{{ ep.num }}話</span>{% if ep.note %} <span class="num special">{{ ep.note }}</span>{% endif %}
    <h3>{{ ep.name }}</h3>
    <p class="sci">{{ ep.scientific }}</p>
    {% if ep.name_en %}<p class="en-name">{{ ep.name_en }}</p>{% endif %}
    <span class="fam">{{ ep.family }}</span>
    <p class="date">{{ ep.date }}</p>
    <p class="links"><a href="{{ '/analyzer/ep' | append: ep.num | append: '/' | relative_url }}">解析ページを見る</a></p>
  </article>
{% endfor %}
</div>
