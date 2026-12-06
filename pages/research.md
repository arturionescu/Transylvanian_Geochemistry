---
layout: page
title: Research Projects
permalink: /research/
---

<h1>Current Research Projects</h1>

<p>
Explore the ongoing research activities of the
Transylvanian Geochemistry Research Group.
Click on a project to discover more.
</p>

<div class="tgrg-project-grid">

{% for project in site.data.projects %}

{% assign project_url = 'pages/research_projects/' | append: project.slug | append: '/' %}
{% assign logo_url = '/assets/img/project-logos/' | append: project.slug | append: '.png' %}

<a href="{{ project_url | relative_url }}"
   class="tgrg-project-card">

  <img
    src="{{ '/assets/img/project-logos/' | append: project.slug | append: '.png' | relative_url }}"
    alt="{{ project.title | escape }} logo"
    loading="lazy">

  <h3>{{ project.title | escape }}</h3>

  <p>{{ project.description | escape }}</p>

</a>

{% endfor %}

</div>

<style>
.tgrg-project-grid {
  display: grid;
  grid-template-columns:
    repeat(auto-fit, minmax(200px, 1fr));
  gap: 24px;
  margin: 30px 0;
}

.tgrg-project-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  padding: 18px;
  border: 1px solid #dddddd;
  border-radius: 12px;
  color: inherit;
  text-decoration: none !important;
  transition: transform 0.2s ease;
}

.tgrg-project-card img {
  display: block;
  width: 100%;
  height: 190px;
  object-fit: contain;
}

.tgrg-project-card h3 {
  font-size: 17px;
  margin: 15px 0 8px;
  color: inherit;
}

.tgrg-project-card p {
  font-size: 13px;
  color: inherit;
  margin: 0;
}

.tgrg-project-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 6px 18px rgba(0,0,0,0.12);
}

.tgrg-project-card:focus-visible {
  outline: 3px solid #245b45;
  outline-offset: 3px;
}
</style>
