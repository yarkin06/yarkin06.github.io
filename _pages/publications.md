---
layout: site-page
title: "Publications"
permalink: /publications/
---

{% comment %}The entries themselves live in _data/publications.yml.{% endcomment %}

{% if site.author.googlescholar %}<p class="lede">You can also find my articles on my <a href="{{ site.author.googlescholar }}">Google Scholar profile</a>.</p>{% endif %}

<h2>Conferences &amp; Journals</h2>

<div class="pubs">
{% for pub in site.data.publications %}{% if pub.type == "conference" %}{% include site/publication.html pub=pub %}{% endif %}{% endfor %}
</div>

<h2>Preprints</h2>

<div class="pubs">
{% for pub in site.data.publications %}{% if pub.type == "preprint" %}{% include site/publication.html pub=pub %}{% endif %}{% endfor %}
</div>
