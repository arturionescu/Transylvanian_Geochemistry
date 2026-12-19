---
layout: page
title: Research Projects
permalink: /research/
---

<h1>Current Research Projects</h1>

<h2>Every project has a story. And apparently, a logo.</h2>

If you ever join us for a day in the field, there is one sentence you should probably be suspicious of.

“Let’s just stop here for five minutes.”

Five minutes later, someone is collecting water samples, someone else is measuring gas concentrations, a discussion about geological structures has started, and somebody is already wondering whether this could become a new research project.

And quite often, it does!

At the Transylvanian Geochemistry Research Group (TGRG), many of our research ideas emerge from unexpected field observations, discussions with colleagues, conversations with local communities, student curiosity or simply from looking at something familiar from a slightly different perspective.

Sometimes, answering one question generates another five. This probably explains why our list of research projects keeps growing.

<details markdown="1">

<summary style="cursor: pointer; color: #0088cc;
font-size: 1.3em; font-weight: bold;">
Why all the logos?
</summary>

There is something fascinating about scientific mission badges. They capture the spirit of exploration, give an identity to a scientific endeavour and create a sense of belonging among the people involved.

Inspired by this tradition, including the expedition badges of our friends at the Giovannelli Lab, we decided to give our research projects their own visual identities.

Each logo tells a small part of a much larger scientific story. The landscapes, geological formations, minerals, microorganisms, instruments and other elements incorporated into their designs reflect the environments we explore, the processes we investigate and the questions we hope to answer.

Behind each of these logos are people. Students taking their first steps into research, colleagues bringing different perspectives, international collaborators sharing their expertise, and occasionally someone who simply had an idea that was too interesting to ignore.
Some of these projects are part of larger funded research programmes, others are independent scientific initiatives, interdisciplinary collaborations, exploratory studies, BSc, MSc or PhD research topics, technological developments or science communication activities. Some will last a few months, others may accompany us throughout our scientific careers.

Together, they form an interconnected and continuously evolving collection of research activities, exploring the relationships between rocks, water, gases, life and people, from the depths of the Earth to its surface and beyond.

And knowing us, there will probably be a few more logos here by the time you visit this page again.

</details>

<h2>Choose a logo, discover the science behind it and meet the people making it happen.</h2>

<div style="text-align: center; margin: 40px 0;">

  <h2 style="color: #086760;">
    The TGRG Research Universe
  </h2>

  <p>
    <em>From Deep Earth to Life and Society</em>
  </p>

  <p>
    One research group. Interconnected scientific questions.
  </p>

  <a href="/research/universe/"
     style="display: inline-block;
            background-color: #086760;
            color: white;
            padding: 14px 28px;
            border-radius: 6px;
            text-decoration: none;
            font-weight: bold;">
    Explore the Research Universe →
  </a>

</div>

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
