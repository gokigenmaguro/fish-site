---
layout: default
title: トップ
hero: true
---

<div class="lead">
釣って、出会って、記録する魚図鑑です。自分で釣った魚だけを集めた「釣魚図鑑」と、小笠原の水中で出会った魚を解析する動画シリーズ「FISH ANALYZER」の2つのコレクションを公開しています。
<div class="stats">
  <span>釣魚図鑑 <b>88</b> 種（目標100種）</span>
  <span>FISH ANALYZER <b>18</b> 話</span>
</div>
<div class="gateways">
  <a class="gate" href="{{ '/zukan/' | relative_url }}">
    <p class="g-title">🎣 釣魚図鑑</p>
    <p class="g-sub">自分で釣った魚だけの図鑑。写真と解説文で1種ずつ紹介します。</p>
    <p class="g-count">88種</p>
  </a>
  <a class="gate" href="#analyzer">
    <p class="g-title">🔍 FISH ANALYZER</p>
    <p class="g-sub">小笠原・父島の水中映像を「解析」するYouTubeショート動画シリーズ。</p>
    <p class="g-count">全18話</p>
  </a>
</div>
</div>

## 釣魚図鑑（新着）

<div class="grid">
{% for sp in site.data.species %}
  <article class="card sq">
    {% if sp.image %}<img src="{{ sp.image | relative_url }}" alt="{{ sp.name }}">{% endif %}
    <span class="no">Fish No.{{ sp.no }}</span>
    <h3>{{ sp.name }}</h3>
    <p class="sci">{{ sp.scientific }}</p>
    <span class="fam">{{ sp.family }}</span>
    <p class="date">{{ sp.date }}</p>
    <p class="links"><a href="{{ sp.url | relative_url }}">図鑑ページを見る</a></p>
  </article>
{% endfor %}
</div>

<p>全88種の一覧は<a href="{{ '/zukan/' | relative_url }}">釣魚図鑑の索引ページ</a>から（あいうえお順・科別）。</p>

<h2 id="analyzer">FISH ANALYZER（YouTubeシリーズ）</h2>

<div class="grid">
{% for ep in site.data.episodes %}
  <article class="card">
    {% if ep.image %}<img src="{{ ep.image | relative_url }}" alt="{{ ep.name }}">{% endif %}
    <span class="no">第{{ ep.no }}話</span>{% if ep.note %} <span class="no special">{{ ep.note }}</span>{% endif %}
    <h3>{{ ep.name }}</h3>
    <p class="sci">{{ ep.scientific }}</p>
    <span class="fam">{{ ep.family }}</span>
    <p class="date">{{ ep.date }}</p>
    <p class="links">{% if ep.youtube %}<a href="{{ ep.youtube }}">YouTubeで見る</a> ／ {% endif %}{% if ep.pixta %}<a href="{{ ep.pixta }}">PIXTAで映像を見る</a>{% endif %}</p>
  </article>
  {% if forloop.index == 6 %}
  <article class="card ad-card">
    <span class="ad-label">広告</span>
    <p class="ad-ph">ここに広告が入ります</p>
  </article>
  {% endif %}
{% endfor %}
</div>
