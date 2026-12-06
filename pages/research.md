---
layout: page
title: Research Projects
permalink: /research/
---

<h1>Research Projects</h1>

<p>
Explore the research activities of the
Transylvanian Geochemistry Research Group,
from volcanic gases and thermal waters to
microbial life and environmental geochemistry.
</p>

<div class="tgrg-project-grid">

{% for project in site.data.projects %}

  <a
    class="tgrg-project-card"
    href="{{ '/research/' | append: project.slug | append: '/' | relative_url }}"
    aria-label="Explore {{ project.title | escape }}">

    <div class="tgrg-project-image">
      <img
        src="{{ '/assets/project-logos/' | append: project.slug | append: '.png' | relative_url }}"
        alt="{{ project.title | escape }} logo"
        loading="lazy"
        width="200"
        height="200">
    </div>

    <h3>{{ project.title | escape }}</h3>

    <p>{{ project.description | escape }}</p>

  </a>

{% endfor %}

</div>

<style>
.tgrg-project-grid {
  display: grid;
  grid-template-columns:
    repeat(auto-fit, minmax(210px, 1fr));
  gap: 24px;
  margin: 35px 0;
}

.tgrg-project-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  padding: 18px;
  border: 1px solid #d6ddd9;
  border-radius: 14px;
  background: transparent;
  color: inherit;
  text-decoration: none !important;
  transition: transform 0.2s ease,
              box-shadow 0.2s ease,
              border-color 0.2s ease;
}

.tgrg-project-image {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  height: 190px;
}

.tgrg-project-image img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.tgrg-project-card h3 {
  font-size: 17px;
  line-height: 1.4;
  margin: 16px 0 8px;
  color: inherit;
}

.tgrg-project-card p {
  font-size: 13px;
  line-height: 1.5;
  margin: 0;
  color: inherit;
}

.tgrg-project-card:hover {
  transform: translateY(-4px);
  border-color: #245b45;
  box-shadow: 0 6px 20px rgba(0,0,0,0.12);
}

.tgrg-project-card:focus-visible {
  outline: 3px solid #245b45;
  outline-offset: 3px;
}

@media (max-width: 480px) {
  .tgrg-project-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px;
  }

  .tgrg-project-card {
    padding: 10px;
  }

  .tgrg-project-image {
    height: 130px;
  }

  .tgrg-project-card h3 {
    font-size: 14px;
  }
}
</style>
