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

## 総集編

<div style="background:var(--card);border:1px solid #6db9ff;border-radius:12px;padding:16px 18px;margin:0 0 18px">
  <p style="margin:0 0 12px">解析No.1からNo.15までを一気見できる長編動画「FISH ANALYZER 総集編vol.1」を公開中です。画像をクリックするとYouTubeで開きます。</p>
  <a href="https://www.youtube.com/watch?v=iyIjWzZ34pc" target="_blank" rel="noopener"><img src="{{ '/assets/compilation-vol1-banner.svg' | relative_url }}" alt="FISH ANALYZER 総集編vol.1" style="width:100%;height:auto;border-radius:8px;display:block"></a>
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
