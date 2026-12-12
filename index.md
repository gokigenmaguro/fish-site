---
layout: default
title: トップ
hero: true
---

<p style="text-align:right;margin:0 0 12px;font-size:13px"><span style="display:inline-block;border:1px solid #6db9ff;border-radius:999px;padding:4px 4px"><span style="color:#ffb703;font-weight:700;padding:0 10px">日本語</span><span style="color:#3363b8">|</span><a href="{{ '/en/' | relative_url }}" style="color:#6db9ff;text-decoration:none;padding:0 10px">English</a></span></p>

<div class="lead">
釣って、出会って、記録する魚図鑑です。自分で釣った魚だけを集めた「釣魚図鑑」と、各地の海の水中で出会った魚を解析する動画シリーズ「FISH ANALYZER」の2つのコレクションを公開しています。
<div class="gateways">
  <a class="gate" href="{{ '/species/' | relative_url }}">
    <p class="g-title"><svg class="g-icon" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2"><rect x="2.5" y="2.5" width="19" height="19" rx="5.5"/><circle cx="12" cy="12" r="4.4"/><circle cx="17.6" cy="6.4" r="1.3" fill="#fff" stroke="none"/></svg>釣魚図鑑</p>
    <p class="g-sub">自分で釣った魚だけの図鑑。写真と解説文で1種ずつ紹介します。</p>
    <p class="g-count">88種</p>
  </a>
  <a class="gate" href="{{ '/analyzer/' | relative_url }}">
    <p class="g-title"><svg class="g-icon" viewBox="0 0 24 24"><rect x="1.8" y="5" width="20.4" height="14" rx="4" fill="#ff0033"/><path d="M10 9.2v5.6L15 12z" fill="#fff"/></svg>FISH ANALYZER</p>
    <p class="g-sub">各地の海の水中映像を「解析」するYouTubeショート動画シリーズ。</p>
    <p class="g-count">全18話</p>
  </a>
</div>
</div>

<div style="background:var(--card);border:1px solid #6db9ff;border-radius:12px;padding:16px 18px;margin:0 0 18px">
  <h2 style="margin:0 0 6px">FISH ANALYZER 総集編vol.1 公開中</h2>
  <p style="margin:0 0 12px">解析No.1からNo.15までを一気見できる長編動画です。画像をクリックするとYouTubeで開きます。</p>
  <a href="https://www.youtube.com/watch?v=iyIjWzZ34pc" target="_blank" rel="noopener"><img src="{{ '/assets/compilation-vol1-banner.svg' | relative_url }}" alt="FISH ANALYZER 総集編vol.1" style="width:100%;height:auto;border-radius:8px;display:block"></a>
</div>

<div class="ad-slot">
  <span class="ad-label">広告</span>
  <a href="https://px.a8.net/svt/ejp?a8mat=4BIJG5+FA4LAA+4NJ4+6HMHT" rel="nofollow">
  <img border="0" width="728" height="90" alt="" src="https://www29.a8.net/svt/bgt?aid=261205493924&wid=003&eno=01&mid=s00000021712001090000&mc=1"></a>
  <img border="0" width="1" height="1" src="https://www16.a8.net/0.gif?a8mat=4BIJG5+FA4LAA+4NJ4+6HMHT" alt="">
</div>

## 釣魚図鑑（新着）

<div class="grid">
{% assign recent = site.data.species | sort: "num" | reverse %}
{% for sp in recent limit:8 %}
  <article class="card sq">
    {% if sp.image %}<img src="{{ sp.image | relative_url }}" alt="{{ sp.name }}">{% endif %}
    <span class="num">Fish No.{{ sp.num }}</span>
    <h3>{{ sp.name }}</h3>
    <p class="sci">{{ sp.scientific }}</p>
    {% if sp.name_en %}<p class="en-name">{{ sp.name_en }}</p>{% endif %}
    <span class="fam">{{ sp.family }}</span>
    <p class="date">{{ sp.latest_date }}</p>
    <p class="links"><a href="{{ sp.url | relative_url }}">図鑑ページを見る</a></p>
  </article>
{% endfor %}
</div>

<p>全88種の一覧は<a href="{{ '/species/' | relative_url }}">釣魚図鑑の索引ページ</a>から（あいうえお順・科別系統図）。</p>

<h2>FISH ANALYZER（新着）</h2>

<div class="grid">
{% assign eps = site.data.episodes | reverse %}
{% for ep in eps limit:7 %}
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
  {% if forloop.index == 6 %}
  <article class="card ad-card">
    <span class="ad-label">広告</span>
    <a href="https://px.a8.net/svt/ejp?a8mat=4BIJG5+BAN4HU+Y92+7XYPKH" rel="nofollow">
    <img border="0" width="160" height="600" alt="" src="https://www24.a8.net/svt/bgt?aid=261205493683&wid=003&eno=01&mid=s00000004439048031000&mc=1"></a>
    <img border="0" width="1" height="1" src="https://www19.a8.net/0.gif?a8mat=4BIJG5+BAN4HU+Y92+7XYPKH" alt="">
  </article>
  {% endif %}
{% endfor %}
</div>

<p>FISH ANALYZERの全話一覧は<a href="{{ '/analyzer/' | relative_url }}">フィッシュアナライザーページ</a>から（第1話から・あいうえお順索引付き）。</p>
