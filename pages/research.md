---
layout: page
title: Research Projects
permalink: /research/
---

<h1>Current Research Projects</h1>

<h2>Every project has a story. And apparently, a logo.</h2>

If you ever join us for a day in the field, there is one sentence you should probably take with a pinch of salt.

*“Let’s just stop here for five minutes.”*

We’ve spotted a mineral spring by the side of the road. It’s bubbling. Someone goes back to the car for a sampling bottle. By the time they return, somebody else has already unpacked the gas analyser, two people are debating where the nearest fault runs, and a local has just told us about another spring a little further up the hill.

So much for five minutes.

Quite a few of our research ideas at the Transylvanian Geochemistry Research Group (TGRG) start somewhere along these lines. Others come from conversations over coffee, discussions with colleagues, unexpected laboratory results or a student asking a seemingly simple question that none of us can quite answer.

The trouble with being curious is that answering one question usually leaves you with several more. Which might explain why this page keeps getting longer.

<details markdown="1">

<summary style="cursor: pointer; color: #0088cc;
font-size: 1.3em; font-weight: bold;">
Why all the logos?
</summary>

We have always liked the idea of scientific expeditions having their own mission badges. There is something rather special about being able to capture a place, a scientific question and the memories of an entire field campaign in a single illustration.

Taking inspiration from the wonderful expedition badges of our friends at the [Giovannelli Lab](https://www.donatogiovannelli.com/missionbadges/), we thought it would be fun to give our research projects an identity of their own.

And, well, we may have got a little carried away.

If you look closely, you will find familiar landscapes, volcanoes, caves, mineral springs, geological structures, tiny microorganisms and the occasional piece of scientific equipment. There is usually a reason why each of them is there.

What you won’t see in the logos are the long days in the field, the muddy boots, the equipment that decides to stop working at the worst possible moment, the endless discussions, the failed experiments and the excitement of finally getting a result that makes sense. Or, even better, one that doesn’t.

Some of the projects below began as a student’s BSc thesis. Others grew out of years of collaboration with friends and colleagues around the world. Some are part of larger funded research programmes, while others are ideas we simply couldn’t resist exploring. A few have taken us into filmmaking, history, traditional architecture and even building our own scientific instruments.

Some will keep us busy for a few months. Others, we suspect, will keep us busy for the rest of our careers.

What brings them all together is our curiosity about the relationships between rocks, water, gases, life and people.

</details>

And as for that second mineral spring further up the hill…

*"Apparently, it’s only another five minutes away."*

<h2>Choose a logo, discover the story behind it and meet the people making it happen.</h2>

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
