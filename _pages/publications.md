---
layout: page
permalink: /publications/
title: Publications
academic: true
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->
<div class="publications">

{% assign accepted_query = '@*[note=Accepted for publication]' %}
{% capture accepted_count %}{% bibliography_count --query {{ accepted_query }} %}{% endcapture %}
{% assign accepted_count = accepted_count | plus: 0 %}
{% if accepted_count > 0 %}
<h2 class="bibliography">Accepted</h2>
{% bibliography --group_by none --query {{ accepted_query }} %}
{% endif %}

{% bibliography --query @*[year] %}

</div>
