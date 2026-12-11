---
layout: page
title: research
permalink: /research/
description:
nav: true
nav_order: 2
sections:
  - title: Research
    category: research
  - title: Projects
    category: projects
---

{% for section in page.sections %}

<h2 class="{% if forloop.first %}mt-2{% else %}mt-5{% endif %} mb-3">{{ section.title }}</h2>

{% if section.category == "research" %}

<p><strong>Current work.</strong> I am doing my MSc thesis in the <a href="https://www.epfl.ch/labs/hqc/">HQC Lab</a> at EPFL with Prof. Pasquale Scarlino and Prof. Bernard Van Heck, working on the realization of a gatemon qubit for junction readout.</p>
{% endif %}

{% assign items = site.projects | where: "category", section.category | sort: "importance" %}
{% for project in items %}

<div class="mb-4">
  <a href="{{ project.url | relative_url }}"><strong>{{ project.title }}</strong></a><br>
  <em class="text-muted">{{ project.context }}</em><br>
  {{ project.description }}
  {% if project.github %}<a href="{{ project.github }}">[code]</a>{% endif %}
</div>
{% endfor %}
{% endfor %}
