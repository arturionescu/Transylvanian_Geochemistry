---
layout: page
menu: false
title: Education
permalink: /education/
description: Carpathian Geochemistry Summer Schools, ReConnect Researchers’ Night events, and the Fluidumvadászok lecture.
schools:
  - title: "Third edition · 21–26 July 2025"
    document: "2025 programme"
    pdf: "/assets/education/carpathian-school-2025.pdf"
    description: "The programme paired fieldwork at Lake Saint Anne, the Mohoș peat bog, and the Ciomadul degassing sites with sessions on fluid geochemistry, soil science, microbiology, geophysics, and geodynamics."
  - title: "Second edition · 15–21 July 2024"
    document: "2024 school circular"
    pdf: "/assets/education/carpathian-school-2024.pdf"
    description: "Participants worked at Lake Saint Anne and in the Ciomadul volcanic complex, with field training in gas and water sampling and measurements of emissions from soils and lakes."
  - title: "First edition · 23–29 July 2023"
    document: "2023 invitation and programme"
    pdf: "/assets/education/carpathian-school-2023.pdf"
    description: "The first school focused on sampling fluids in volcanic and tectonic settings, interpreting geochemical measurements, and building conceptual models. The programme included work at Băile Balvanyos and visits to Lake Saint Anne and Corund."
---

<h1 id="education">Education</h1>

<nav class="education-nav" aria-label="On this page">
  <a href="#summer-schools">Carpathian schools</a>
  <a href="#researchers-night">ReConnect events</a>
  <a href="#public-lectures" lang="hu">Fluidumvadászok</a>
</nav>

<h2 id="summer-schools">Carpathian Fluid Geochemistry Summer School</h2>

We held our first three summer schools in Romania’s Eastern Carpathians. Below you’ll find the original programmes and a few of the questions we took into the field.

{% assign education_pdf_viewer = '/assets/pdfjs/web/viewer.html' | relative_url %}
<div class="education-outreach education-school-list">
  {% for school in page.schools %}
    {% assign pdf_url = school.pdf | relative_url %}
    <article>
      <h3>{{ school.title | escape }}</h3>
      <p>{{ school.description | escape }}</p>
      <details class="education-pdf">
        <summary>Read the {{ school.document | escape }} on this page</summary>
        <iframe src="{{ education_pdf_viewer }}?file={{ pdf_url | url_encode }}"
                title="Carpathian Fluid Geochemistry Summer School · {{ school.document | escape }}"
                loading="lazy"
                allowfullscreen></iframe>
      </details>
      <p><a href="{{ pdf_url }}">Open the {{ school.document | escape }} as a PDF</a></p>
    </article>
  {% endfor %}
</div>

<h2 id="researchers-night">European Researchers’ Night · ReConnect</h2>

<div class="education-outreach">
  <div class="education-poster-grid">
    <article>
      <a href="{{ '/assets/education/reconnect-2025.jpg' | relative_url }}" aria-label="View the full ReCoNnect 2025 poster">
        <img src="{{ '/assets/education/reconnect-2025.jpg' | relative_url }}" width="2000" height="1414" loading="lazy"
             alt="ReCoNnect 2025 poster showing a researcher amid volcanic vapour">
      </a>
      <h3 lang="ro">Alchimia Pământului</h3>
      <p class="education-event-date"><time datetime="2025-09-26">26 September 2025</time> · Cluj-Napoca</p>
      <p lang="ro">Ce ne zic rocile: vulcanism și prelevarea de gaze și ape.</p>
      <p><a href="https://enviro.ubbcluj.ro/noaptea-cercetatorilor-reconnect/">2025 event announcement</a></p>
    </article>
    <article>
      <a href="{{ '/assets/education/reconnect-2024.jpg' | relative_url }}" aria-label="View the full ReCoNnect 2024 poster">
        <img src="{{ '/assets/education/reconnect-2024.jpg' | relative_url }}" width="2000" height="1414" loading="lazy"
             alt="Breaking Gas poster showing volcanic gas sampling underwater">
      </a>
      <h3>Breaking Gas</h3>
      <p class="education-event-date"><time datetime="2024-09-30">30 September 2024</time> · Cluj-Napoca</p>
      <p>A public demonstration of how researchers sample volcanic gases on land and underwater.</p>
      <p><a href="{{ '/3-breaking-gas/' | relative_url }}">Read the group’s event report</a></p>
    </article>
    <article>
      <a href="{{ '/assets/education/reconnect-2023.jpg' | relative_url }}" aria-label="View the full ReCoNnect 2023 poster">
        <img src="{{ '/assets/education/reconnect-2023.jpg' | relative_url }}" width="1200" height="630" loading="lazy"
             alt="ReCoNnect 2023 poster showing two researchers at a volcanic gas vent">
      </a>
      <h3 lang="ro">Din provocările unei cariere de cercetator</h3>
      <p class="education-event-date"><time datetime="2023-09-30">30 September 2023</time> · Cluj-Napoca</p>
      <p lang="ro">Emisiile de gaze vulcanice: hazard sau risc pentru sănătatea umană?</p>
      <p><a href="https://enviro.ubbcluj.ro/noaptea-cercetatorilor-2023/">2023 event programme</a></p>
    </article>
  </div>

  <article class="education-museum">
    <h3 lang="ro">Noaptea Cercetătorilor la Muzeul de Mineralogie</h3>
    <p class="education-event-date"><time datetime="2024-09-27T13:00:00+03:00">27 September 2024, 13:00</time> · Victor Gorduza County Museum of Mineralogy, Baia Mare</p>
    <p><strong lang="ro">Cercetarea și monitorizarea zonelor vulcanic active – premiză a prevenirii dezastrelor naturale</strong></p>
    <ul>
      <li><span lang="ro">„Vulcanii și monitorizarea acestora”</span>, a lecture by Associate Professor Marinel Kovacs.</li>
      <li><span lang="ro">„Monitorizarea activității vulcanilor cu ajutorul geochimiei gazelor – de la teorie la aplicații”</span>, a lecture by Dr. Artur Ionescu.</li>
      <li>Hands-on workshop with solid materials produced by volcanic activity.</li>
      <li>Simulated eruption using a teaching model.</li>
      <li>Demonstration of active-volcano monitoring techniques using a professional model.</li>
    </ul>
    <h4>Event report</h4>
    <p>More than 90 students and teachers from Mihai Eminescu National College in Baia Mare took part. Marinel Kovacs explained how volcanoes work and why they are monitored. Artur Ionescu showed what the composition of volcanic gases can reveal about a volcano’s activity.</p>
    <p>In the workshop, students examined volcanic rocks and viewed specimens under binocular microscopes. They watched a simulated eruption and used a professional model to see how researchers track volcanic activity through gas and temperature measurements.</p>
    <p><a href="https://www.muzeuminbm.ro/2024/10/vulcanism-monitorizare-si-riscuri/" hreflang="ro">Museum report and photographs (Romanian)</a> · <a href="{{ '/2-volcanism-monitoring-and-risk/' | relative_url }}">TGRG event report (English)</a></p>
  </article>
</div>

<h2 id="public-lectures">Public lectures</h2>

<div class="education-outreach">
  <article class="education-lecture">
    <a href="{{ '/assets/education/fluidumvadaszok-2026.png' | relative_url }}" aria-label="View the full Fluidumvadászok lecture poster">
      <img src="{{ '/assets/education/fluidumvadaszok-2026.png' | relative_url }}" width="748" height="1080" loading="lazy"
           alt="Fluidumvadászok poster with a portrait of Dr. Artur Ionescu">
    </a>
    <div>
      <h3 lang="hu">Fluidumvadászok</h3>
      <p lang="hu">Mintavételtől a felszín alatti folyamatokig</p>
      <p class="education-event-date">Dr. Artur Ionescu · <time datetime="2026-10-09">9 October 2026</time></p>
      <p>Babeș–Bolyai University, Sfântu Gheorghe (Sepsiszentgyörgy) Externsion · Faculty of Environmnetal Sciences and Engineering</p>
      <p>A lecture in Hungarian on how researchers use samples collected in the field to investigate processes below the surface.</p>
    </div>
  </article>
  <article class="education-lecture" style="margin-top: 1.5rem;">
    <a href="{{ '/assets/education/biroul-meu-poster.png' | relative_url }}"
     aria-label="View the full Biroul meu lecture poster">
      <img src="{{ '/assets/education/biroul-meu-poster.png' | relative_url }}"
         width="3367" height="4762" loading="lazy"
         alt="Lecture poster showing a volcano, an ice cave, and field sampling beside a spring">
  </a>
  <div>
    <h3 lang="ro">Biroul meu, între foc, gheață și gaze</h3>
    <p lang="ro">O zi (aproape) normală din viața unui cercetător</p>
    <p class="education-event-date">Dr. Artur Ionescu · Romanian</p>
    <p>A talk about what a day of geochemistry fieldwork can look like, from volcanoes and ice caves to sampling at mineral springs. At Colegiul Tehnic Ana Aslan from Cluj-Napoca, 12.01.2026</p>
  </div>
</article>
</div>

<style>
  #education {
    color: #009de1;
  }

  .education-nav {
    box-sizing: border-box;
    display: flex;
    flex-wrap: wrap;
    gap: .25rem 1rem;
    max-width: 50rem;
    margin: 1.25rem auto 0;
    padding-inline: 1.25rem;
    font: 400 1.0625rem / 1.875rem "Titillium Web", "Helvetica Neue", Helvetica, sans-serif;
  }

  @media (min-width: 37.5rem) {
    .education-nav { font-size: 1.25rem; }
  }

  #summer-schools,
  #researchers-night,
  #public-lectures {
    scroll-margin-top: 4rem;
  }

  .education-outreach {
    box-sizing: border-box;
    max-width: 50rem;
    margin: 1.25rem auto 0;
    padding-inline: 1.25rem;
  }

  .education-poster-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 14rem), 1fr));
    gap: 1rem;
  }

  .education-poster-grid article {
    min-width: 0;
    padding: .8rem;
    border: 1px solid rgba(95, 116, 105, .4);
    border-radius: .5rem;
  }

  .post-content .education-poster-grid img {
    display: block;
    width: 100%;
    height: auto;
    padding: 0;
  }

  .post-content .education-outreach h3,
  .post-content .education-outreach h4,
  .post-content .education-outreach p {
    margin: .45rem 0 0;
    padding: 0;
  }

  .post-content .education-outreach .education-event-date {
    font-size: .95rem;
  }

  .education-museum {
    margin-top: 1.75rem;
  }

  .post-content .education-museum ul {
    padding-inline-start: 1.5rem;
  }

  .education-school-list article + article {
    margin-top: 1.25rem;
  }

  .education-pdf {
    margin-top: .65rem;
    color: inherit;
  }

  .education-pdf summary {
    cursor: pointer;
    font: 600 1.0625rem / 1.6 "Titillium Web", "Helvetica Neue", Helvetica, sans-serif;
  }

  .post-content .education-pdf iframe {
    box-sizing: border-box;
    width: 100%;
    height: clamp(22rem, 75vh, 52rem);
    max-width: none;
    margin: .5rem 0 0;
    padding: 0;
    border: 1px solid rgba(95, 116, 105, .4);
    border-radius: .5rem;
  }

  .education-lecture {
    display: grid;
    grid-template-columns: minmax(0, 12rem) minmax(0, 1fr);
    gap: 1rem;
    align-items: start;
  }

  .post-content .education-lecture img {
    width: 100%;
    height: auto;
    padding: 0;
  }

  @media (max-width: 35rem) {
    .education-lecture { grid-template-columns: minmax(0, 1fr); }
    .education-lecture > a { max-width: 12rem; }
  }
</style>
