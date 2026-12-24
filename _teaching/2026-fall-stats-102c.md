---
title: "STATS 102C: Introduction to Monte Carlo Methods"
collection: teaching
type: "Teaching Assistant"
permalink: /teaching/2026-fall-stats-102c
venue: "UCLA, Department of Statistics and Data Science"
date: 2026-10-01
location: "Los Angeles, California"
---

I led discussion sections for STATS 102C, "Introduction to Monte Carlo Methods," at UCLA in Fall 2026. I wrote these notes for the discussions. Each note combines the theory with worked examples in R.

{% assign notes = site.teaching | where: "course", "STATS 102C" | sort: "discussion" %}
<ul class="dated">
{% for n in notes %}<li><span class="muted">Disc {{ n.discussion }}</span><a href="{{ n.url | relative_url }}">{{ n.title }}</a></li>
{% endfor %}<li><span class="muted">Disc 11</span><span><a href="{{ '/files/stats-102c/stats102c_disc11.pdf' | relative_url }}">Metropolis–Hastings Examples, Gibbs Sampling, and Autocorrelation</a> (PDF)</span></li>
</ul>
