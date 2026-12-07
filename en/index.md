---
layout: default
title: Home
hero: true
lang: en
---

<p style="text-align:right;margin:0 0 12px;font-size:13px"><span style="display:inline-block;border:1px solid #6db9ff;border-radius:999px;padding:4px 4px"><a href="{{ '/' | relative_url }}" style="color:#6db9ff;text-decoration:none;padding:0 10px">日本語</a><span style="color:#3363b8">|</span><span style="color:#ffb703;font-weight:700;padding:0 10px">English</span></span></p>

<div class="lead">
A fish encyclopedia of fish I caught and fish I met. This site brings together two collections: the "Angling Fish Encyclopedia," featuring only fish I caught myself, and "FISH ANALYZER," a video series that analyzes fish encountered underwater in seas near and far.
<div class="gateways">
  <a class="gate" href="{{ '/species/' | relative_url }}">
    <p class="g-title"><svg class="g-icon" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2"><rect x="2.5" y="2.5" width="19" height="19" rx="5.5"/><circle cx="12" cy="12" r="4.4"/><circle cx="17.6" cy="6.4" r="1.3" fill="#fff" stroke="none"/></svg>Angling Fish Encyclopedia</p>
    <p class="g-sub">An encyclopedia of fish I caught myself, introduced one species at a time with photos and notes.</p>
    <p class="g-count">88 species</p>
  </a>
  <a class="gate" href="{{ '/analyzer/' | relative_url }}">
    <p class="g-title"><svg class="g-icon" viewBox="0 0 24 24"><rect x="1.8" y="5" width="20.4" height="14" rx="4" fill="#ff0033"/><path d="M10 9.2v5.6L15 12z" fill="#fff"/></svg>FISH ANALYZER</p>
    <p class="g-sub">A YouTube Shorts series that "analyzes" underwater footage of fish from seas near and far.</p>
    <p class="g-count">18 episodes</p>
  </a>
</div>
</div>

<div class="ad-slot">
  <span class="ad-label">Advertisement</span>
  <a href="https://px.a8.net/svt/ejp?a8mat=4BIJG5+FA4LAA+4NJ4+6GZCH" rel="nofollow">
  <img border="0" width="728" height="90" alt="" src="https://www28.a8.net/svt/bgt?aid=261205493924&wid=003&eno=01&mid=s00000021712001087000&mc=1"></a>
  <img border="0" width="1" height="1" src="https://www17.a8.net/0.gif?a8mat=4BIJG5+FA4LAA+4NJ4+6GZCH" alt="">
</div>

## Angling Fish Encyclopedia (Latest)

<div class="grid">
{% assign recent = site.data.species | sort: "num" | reverse %}
{% for sp in recent limit:8 %}
  <article class="card sq">
    {% if sp.image %}<img src="{{ sp.image | relative_url }}" alt="{{ sp.name_en | default: sp.scientific }}">{% endif %}
    <span class="num">Fish No.{{ sp.num }}</span>
    <h3>{{ sp.name_en | default: sp.scientific }}</h3>
    <p class="sci">{{ sp.scientific }}</p>
    <span class="fam">{{ sp.family_en | default: sp.family }}</span>
    <p class="date">{{ sp.latest_date }}</p>
    <p class="links"><a href="{{ sp.url | relative_url }}">View species page</a></p>
  </article>
{% endfor %}
</div>

<p>See all 88 species on the <a href="{{ '/species/' | relative_url }}">index page</a> (alphabetical order, with a taxonomy tree by family).</p>

<h2>FISH ANALYZER (Latest)</h2>

<div class="grid">
{% assign eps = site.data.episodes | reverse %}
{% for ep in eps limit:7 %}
  <article class="card">
    {% if ep.image %}<a href="{{ '/analyzer/ep' | append: ep.num | append: '/' | relative_url }}"><img src="{{ ep.image | relative_url }}" alt="{{ ep.name_en | default: ep.scientific }}"></a>{% endif %}
    <span class="num">Episode {{ ep.num }}</span>{% if ep.note %} <span class="num special">{{ ep.note }}</span>{% endif %}
    <h3>{{ ep.name_en | default: ep.scientific }}</h3>
    <p class="sci">{{ ep.scientific }}</p>
    <span class="fam">{{ ep.family_en | default: ep.family }}</span>
    <p class="date">{{ ep.date | replace: " 公開", "" }}</p>
    <p class="links"><a href="{{ '/analyzer/ep' | append: ep.num | append: '/' | relative_url }}">View episode page</a></p>
  </article>
  {% if forloop.index == 6 %}
  <article class="card ad-card">
    <span class="ad-label">Advertisement</span>
    <a href="https://px.a8.net/svt/ejp?a8mat=4BIJG5+BAN4HU+Y92+7XYPKH" rel="nofollow">
    <img border="0" width="160" height="600" alt="" src="https://www24.a8.net/svt/bgt?aid=261205493683&wid=003&eno=01&mid=s00000004439048031000&mc=1"></a>
    <img border="0" width="1" height="1" src="https://www19.a8.net/0.gif?a8mat=4BIJG5+BAN4HU+Y92+7XYPKH" alt="">
  </article>
  {% endif %}
{% endfor %}
</div>

<p>See all FISH ANALYZER episodes on the <a href="{{ '/analyzer/' | relative_url }}">FISH ANALYZER page</a> (from Episode 1, with an alphabetical index).</p>
