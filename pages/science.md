---
layout: page
title: The Science
permalink: /science/
description: Publications and scientific outputs of TGRG
---

<section class="tgrg-science">

  <h1>Publications & Scientific Outputs</h1>

  <p>
    Explore the scientific contributions of the
    Transylvanian Geochemistry Research Group,
    from deep carbon emissions and volcanology
    to hydrogeochemistry and microbial life.
  </p>

  <div class="tgrg-pub-filters">

    <label for="pub-search">Search publications</label>
    <input
      id="pub-search"
      type="search"
      placeholder="Title, author, journal..."
      autocomplete="off">

    <div class="tgrg-filter-row">

      <select id="pub-type" aria-label="Publication type">
        <option value="">All output types</option>
        <option value="article">Journal articles</option>
        <option value="proceeding">Proceedings</option>
        <option value="conference_contribution">Conference contributions</option>
        <option value="preprint">Preprints</option>
        <option value="thesis">Theses</option>
        <option value="internship">Internships</option>
      </select>

      <select id="pub-year" aria-label="Publication year">
        <option value="">All years</option>
      </select>

      <select id="pub-topic" aria-label="Research topic">
        <option value="">All research topics</option>
      </select>

    </div>

    <p id="pub-count" aria-live="polite"></p>

  </div>

  <div id="tgrg-publications">

  {% assign publications = site.data.publications %}
  {% if site.data.conference_contributions %}
    {% assign publications = publications | concat: site.data.conference_contributions %}
  {% endif %}
  {% assign publications = publications | sort: "year", "first" | reverse %}

  {% for pub in publications %}

    <article
      class="tgrg-pub-card"
      data-type="{{ pub.type | escape }}"
      data-year="{{ pub.year }}"
      data-topics="{{ pub.topics | join: '|' | escape }}"
      data-search="{{ pub.title | append: ' ' | append: pub.authors | append: ' ' | append: pub.venue | downcase | escape }}">

      <div class="tgrg-pub-meta">
        <span>{{ pub.type | replace: "_", " " | capitalize }}</span>
        {% if pub.year %}<span>{{ pub.year }}</span>{% endif %}
      </div>

      <h3>{{ pub.title | escape }}</h3>

      <p class="tgrg-pub-authors">
        {{ pub.authors | escape }}
      </p>

      <p class="tgrg-pub-venue">
        {{ pub.venue | escape }}
        {% if pub.details %}
          · {{ pub.details | escape }}
        {% endif %}
      </p>

      {% if pub.topics.size > 0 %}
        <div class="tgrg-pub-topics">
          {% for topic in pub.topics %}
            <span>{{ topic | escape }}</span>
          {% endfor %}
        </div>
      {% endif %}

      <div class="tgrg-pub-links">

        {% if pub.doi %}
          <a href="https://doi.org/{{ pub.doi | escape }}"
             target="_blank" rel="noopener noreferrer">
            DOI
          </a>
        {% endif %}

        {% if pub.pdf %}
          <a href="{{ pub.pdf | relative_url }}"
             target="_blank" rel="noopener noreferrer">
            PDF
          </a>
        {% endif %}

        {% for member_id in pub.members %}
          {% assign member = site.authors
             | where: "name", member_id | first %}

          {% if member %}
            <a href="{{ member.url | relative_url }}">
              {{ member.display_name | escape }}
            </a>
          {% endif %}
        {% endfor %}

      </div>

      {% if pub.projects.size > 0 %}
        <div class="tgrg-pub-projects">
          <small>Associated projects:</small>

          {% for project_slug in pub.projects %}
            {% assign project = site.data.projects
               | where: "slug", project_slug | first %}

            {% if project %}
              {% assign project_link = '/pages/research_projects/'
                 | append: project.slug | append: '/' %}

              <a href="{{ project_link | relative_url }}">
                {{ project.title | escape }}
              </a>
            {% endif %}
          {% endfor %}
        </div>
      {% endif %}

    </article>

  {% endfor %}

  </div>

  <p id="pub-empty" hidden>
    No publications match your search.
  </p>

  <p class="tgrg-pub-archive">
    <a href="{{ '/science/archive/' | relative_url }}">
      View the original publications archive
    </a>
  </p>

</section>

<style>
.tgrg-science {
  max-width: 950px;
  margin: 0 auto 50px;
}

.tgrg-science h1,
.tgrg-science h3 {
  text-transform: none;
  letter-spacing: normal;
}

.tgrg-pub-filters {
  margin: 30px 0;
}

.tgrg-pub-filters label {
  display: block;
  font-size: 14px;
  margin-bottom: 8px;
}

.tgrg-pub-filters input,
.tgrg-pub-filters select {
  width: 100%;
  min-width: 0;
  padding: 11px;
  border: 1px solid #aebbb4;
  border-radius: 7px;
  box-sizing: border-box;
  background: transparent;
  color: inherit;
  font: inherit;
  font-size: 14px;
}

.tgrg-filter-row {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 12px;
  margin-top: 12px;
}

#pub-count {
  font-size: 13px;
  opacity: 0.75;
}

.tgrg-pub-card {
  padding: 22px 0;
  border-bottom: 1px solid #d6ddd9;
}

.tgrg-pub-card[hidden],
#pub-empty[hidden] {
  display: none !important;
}

.tgrg-pub-meta {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  opacity: 0.7;
  margin-bottom: 10px;
}

.tgrg-pub-card h3 {
  font-size: 19px;
  line-height: 1.4;
  font-weight: 600;
  margin: 0 0 9px;
}

.tgrg-pub-authors {
  font-size: 14px;
  line-height: 1.6;
  margin: 0 0 6px;
}

.tgrg-pub-venue {
  font-size: 13px;
  font-style: italic;
  opacity: 0.8;
  margin: 0 0 12px;
}

.tgrg-pub-topics {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin: 10px 0;
}

.tgrg-pub-topics span {
  font-size: 11px;
  padding: 4px 9px;
  border: 1px solid #aebbb4;
  border-radius: 20px;
}

.tgrg-pub-links,
.tgrg-pub-projects {
  display: flex;
  gap: 14px;
  align-items: center;
  flex-wrap: wrap;
  margin-top: 12px;
  font-size: 13px;
}

.tgrg-pub-links a,
.tgrg-pub-projects a,
.tgrg-pub-archive a {
  color: inherit;
  text-decoration: underline;
  text-decoration-color: #245b45;
  text-underline-offset: 3px;
}

.tgrg-science a:focus-visible {
  outline: 3px solid #245b45;
  outline-offset: 3px;
}

.tgrg-pub-archive {
  margin-top: 35px;
  font-size: 14px;
}

@media (max-width: 650px) {
  .tgrg-filter-row {
    grid-template-columns: 1fr;
  }
}
</style>

<script>
document.addEventListener("DOMContentLoaded", function () {

  const cards = Array.from(
    document.querySelectorAll(".tgrg-pub-card")
  );

  const search = document.getElementById("pub-search");
  const type = document.getElementById("pub-type");
  const year = document.getElementById("pub-year");
  const topic = document.getElementById("pub-topic");
  const count = document.getElementById("pub-count");
  const empty = document.getElementById("pub-empty");

  const years = [...new Set(
    cards.map(card => card.dataset.year).filter(Boolean)
  )].sort((a, b) => Number(b) - Number(a));

  years.forEach(value => {
    year.add(new Option(value, value));
  });

  const topics = [...new Set(
    cards.flatMap(card =>
      (card.dataset.topics || "")
        .split("|")
        .filter(Boolean)
    )
  )].sort();

  topics.forEach(value => {
    topic.add(new Option(value, value));
  });

  function updatePublications() {

    const query = search.value.toLocaleLowerCase().trim();
    let visible = 0;

    cards.forEach(card => {

      const matchesSearch =
        (card.dataset.search || "").includes(query);

      const matchesType =
        !type.value ||
        card.dataset.type === type.value;

      const matchesYear =
        !year.value ||
        card.dataset.year === year.value;

      const matchesTopic =
        !topic.value ||
        (card.dataset.topics || "")
          .split("|").includes(topic.value);

      const show =
        matchesSearch &&
        matchesType &&
        matchesYear &&
        matchesTopic;

      card.hidden = !show;

      if (show) visible++;
    });

    count.textContent =
      visible + " scientific outputs found";

    empty.hidden = visible !== 0;
  }

  search.addEventListener("input", updatePublications);
  type.addEventListener("change", updatePublications);
  year.addEventListener("change", updatePublications);
  topic.addEventListener("change", updatePublications);

  updatePublications();
});
</script>
