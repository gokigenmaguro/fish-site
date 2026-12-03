---
layout: default
title: 釣魚図鑑 索引
permalink: /species/
---

<div class="lead">
自分で釣った魚だけの図鑑「釣魚図鑑」の索引です。全{{ site.species_count }}種を、あいうえお順と科別系統図に並べています。気になる魚を選ぶと、写真と解説、釣行記録のページが開きます。もとの投稿は<a href="https://www.instagram.com/gokigenmaguro">Instagram（@gokigenmaguro）</a>で公開しています。Fish No.順の記録はInstagramをご覧ください。
</div>

## あいうえお順

<div class="grid">
{% assign sorted = site.data.species | sort: "name" %}
{% for sp in sorted %}
  <article class="card sq">
    {% if sp.image %}<img src="{{ sp.image | relative_url }}" alt="{{ sp.name }}">{% endif %}
    <span class="num">Fish No.{{ sp.num }}</span>
    <h3>{{ sp.name }}</h3>
    <p class="sci">{{ sp.scientific }}</p>
    <span class="fam">{{ sp.family }}</span>
    <p class="date">{{ sp.date }}</p>
    <p class="links"><a href="{{ sp.url | relative_url }}">図鑑ページを見る</a></p>
  </article>
{% endfor %}
</div>

## 科別（系統図）

科を選ぶと、その科の魚が属ごとに表示されます。

<div class="tree">
{% assign groups = site.data.species | group_by: "family" | sort: "name" %}
{% for group in groups %}
<details>
  <summary>{{ group.name }}（{{ group.items | size }}種）</summary>
  {% assign genera = group.items | group_by_exp: "sp", "sp.scientific | split: ' ' | first" | sort: "name" %}
  {% for g in genera %}
  <div class="genus">
    <span class="gname">{{ g.name }}</span>
    <ul>
      {% assign items = g.items | sort: "num" %}
      {% for sp in items %}<li><a href="{{ sp.url | relative_url }}">Fish No.{{ sp.num }} {{ sp.name }}</a></li>{% endfor %}
    </ul>
  </div>
  {% endfor %}
</details>
{% endfor %}
</div>
