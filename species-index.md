---
layout: default
title: 釣魚図鑑 索引
permalink: /species/
---

<div class="lead">
自分で釣った魚だけの図鑑「釣魚図鑑」の索引です。全{{ site.species_count }}種を、あいうえお順と科別に並べています。気になる魚を選ぶと、写真と解説、釣行記録のページが開きます。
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

## 科別

{% assign groups = site.data.species | group_by: "family" | sort: "name" %}
{% for group in groups %}
<h3 style="font-size:16px;margin:22px 0 10px;color:#eaf7ff">{{ group.name }}（{{ group.items | size }}種）</h3>
<div class="grid">
{% assign items = group.items | sort: "name" %}
{% for sp in items %}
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
{% endfor %}
