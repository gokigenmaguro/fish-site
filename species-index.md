---
layout: default
title: 釣魚図鑑 索引
permalink: /species/
wide: true
---

<div class="lead">
自分で釣った魚だけの図鑑「釣魚図鑑」の索引です。全{{ site.species_count }}種をあいうえお順に並べています。分類から探す場合は、系統図（マインドマップ）をご利用ください。気になる魚を選ぶと、写真と解説、釣行記録のページが開きます。もとの投稿は<a href="https://www.instagram.com/gokigenmaguro">Instagram（@gokigenmaguro）</a>で公開しています。Fish No.順の記録はInstagramをご覧ください。
</div>

<div class="with-side">
<aside class="side">
{% include taxonomy-tree.html %}
</aside>
<div class="side-main">

## あいうえお順

<div class="grid">
{% assign sorted = site.data.species | sort: "name" %}
{% for sp in sorted %}
  <article class="card sq">
    {% if sp.image %}<img src="{{ sp.image | relative_url }}" alt="{{ sp.name }}">{% endif %}
    <span class="num">Fish No.{{ sp.num }}</span>
    <h3>{{ sp.name }}</h3>
    <p class="sci">{{ sp.scientific }}</p>
    {% if sp.name_en %}<p class="en-name">{{ sp.name_en }}</p>{% endif %}
    <span class="fam">{{ sp.family }}</span>
    <p class="date">{{ sp.date }}</p>
    <p class="links"><a href="{{ sp.url | relative_url }}">図鑑ページを見る</a></p>
  </article>
{% endfor %}
</div>

</div>
</div>
