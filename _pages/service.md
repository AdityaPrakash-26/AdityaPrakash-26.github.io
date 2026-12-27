---
layout: page
permalink: /service/
title: service
nav: true
nav_order: 3
---

<!-- _pages/service.md -->
<!-- Entries live in _data/service.yml. Layout: a year column beside plain text, under small uppercase headings. -->

<style>
  .section-heading {
    position: relative;
    font-size: 1.1rem;
    font-weight: 400;
    color: var(--global-text-color-light);
    margin-top: 2.2rem;
    margin-bottom: 1rem;
    padding-bottom: 0.6rem;
    text-transform: uppercase;
    letter-spacing: 1.5px;
    border-bottom: 1px solid var(--global-text-color-light);
  }
  .section-heading::after {
    content: "";
    position: absolute;
    left: 0;
    bottom: -1px;
    height: 2px;
    width: 64px;
    background: var(--global-theme-color);
  }
  .service-list {
    margin: 0 0 1.4rem 0;
    padding: 0;
    list-style: none;
  }
  .service-list li {
    display: flex;
    gap: 14px;
    margin-bottom: 8px;
    font-size: 0.95rem;
    line-height: 1.55;
  }
  .service-date {
    flex-shrink: 0;
    min-width: 90px;
    color: var(--global-text-color-light);
    font-variant-numeric: tabular-nums;
  }
  .service-place {
    text-decoration: underline;
    text-underline-offset: 2px;
  }
  .service-note {
    display: block;
    font-size: 0.88rem;
    color: var(--global-text-color-light);
  }
  .service-plain {
    font-size: 0.95rem;
    line-height: 1.8;
    margin-bottom: 1.4rem;
  }
</style>

<h2 class="section-heading">Teaching Experience</h2>
<ul class="service-list">
  {% for item in site.data.service.teaching %}
    <li><span class="service-date">{{ item.date }}</span><span>{{ item.role }}, <span class="service-place">{{ item.place }}</span>, {{ item.course }}</span></li>
  {% endfor %}
</ul>

<h2 class="section-heading">Presentations</h2>
<ul class="service-list">
  {% for item in site.data.service.presentations %}
    <li><span class="service-date">{{ item.date }}</span><span>{% if item.link %}<a href="{{ item.link }}">{{ item.title }}</a>{% else %}{{ item.title }}{% endif %}, <span class="service-place">{{ item.place }}</span>{% if item.description %}<span class="service-note">{{ item.description }}</span>{% endif %}</span></li>
  {% endfor %}
</ul>

<h2 class="section-heading">Conference Service</h2>
<ul class="service-list">
  {% for item in site.data.service.conference %}
    <li><span class="service-date">{{ item.year }}</span><span>{{ item.text }}</span></li>
  {% endfor %}
</ul>

<h2 class="section-heading">Journal Reviewer</h2>
<div class="service-plain">
  {% for journal in site.data.service.journal_reviewer %}
    <div>{{ journal }}</div>
  {% endfor %}
</div>
