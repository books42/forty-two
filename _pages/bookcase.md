---
layout: page
title: Βιβλιοθήκη
permalink: /bookcase/
description: Ενδιαφέροντα άρθρα, βιβλία και άλλα επιστημονικά νέα
nav: true
nav_order: 6
horizontal: false
---

<!-- pages/bookcase.md -->
<div class="bookcase">
{% if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized bookcase -->
  {% for category in page.display_categories %}
  <a id="{{ category }}" href=".#{{ category }}">
    <h2 class="category">{{ category }}</h2>
  </a>
  {% assign categorized_bookcase = site.bookcase | where: "category", category %}
  {% assign sorted_projects = categorized_bookcase | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal %}
  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_bookcase %}
      {% include bookcase_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_bookcase %}
      {% include bookcase.liquid %}
    {% endfor %}
  </div>
  {% endif %}
  {% endfor %}

{% else %}

<!-- Display projects without categories -->

{% assign sorted_bookcase = site.bookcase | sort: "importance" %}

  <!-- Generate cards for each project -->

{% if page.horizontal %}

  <div class="container">
    <div class="row row-cols-1 row-cols-md-2">
    {% for project in sorted_bookcase %}
      {% include projects_horizontal.liquid %}
    {% endfor %}
    </div>
  </div>
  {% else %}
  <div class="row row-cols-1 row-cols-md-3">
    {% for project in sorted_bookcase %}
      {% include bookcase.liquid %}
    {% endfor %}
  </div>
  {% endif %}
{% endif %}
</div>
