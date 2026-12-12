---
layout: profile
title: Publications
permalink: /publications/
---

<p>See <a href="{{ site.author.googlescholar | escape }}">Google Scholar ↗</a> for current citation counts.</p>
<div class="filters" role="group" aria-label="Filter publications" hidden>
  <button type="button" aria-pressed="true" data-mode="selected">Selected</button>
  <button type="button" aria-pressed="false" data-mode="all">All papers ({{ site.data.papers | size }})</button>
</div>
<div id="papers">
{% for paper in site.data.papers %}
{% if paper.year != last_year %}
<h2>{{ paper.year }}</h2>
{% assign last_year = paper.year %}
{% endif %}
<article class="paper" data-selected="{{ paper.selected }}">
  <h3><a href="{{ paper.url }}">{{ paper.title | escape }}</a></h3>
  <p>{{ paper.authors | escape | replace: 'Jun Chen', '<strong>Jun Chen</strong>' }}</p>
  <b>{{ paper.venue }}</b>
</article>
{% endfor %}
</div>
<script>
(function () {
  const controls = document.querySelector('.filters');
  const buttons = controls.querySelectorAll('button');
  const others = document.querySelectorAll('[data-selected="false"]');
  function show(mode) {
    others.forEach(paper => { paper.hidden = mode === 'selected' });
    buttons.forEach(b => b.setAttribute('aria-pressed', String(mode === b.dataset.mode)));
  }
  buttons.forEach(b => b.addEventListener('click', () => show(b.dataset.mode)));
  show('selected');
  controls.hidden = false;
})();
</script>
