---
layout: page
menu: false
date: '2020-02-27 01:53:59'
title: About Us and Who We Are
permalink: /project/
description: About
---

<h1 id="about-us-and-who-we-are">About Us and Who We Are</h1>

We are a team of geochemists, geologists, microbiologists, engineers, environmental scientists, explorers and storytellers, brought together by one shared curiosity:

**What happens benetath our feet?**

Put a geochemist, a microbiologist and a geologist beside a bubbling spring and give them ten minutes. One will want to catch the gas. Another will be examining the thin film growing on the stones. The third may already be halfway up the hillside, trying to work out why the water comes out here.

At the Transylvanian Geochemistry Research Group, we usually end up wanting to know all three things. What’s in the bubbles? What lives in the water? And why this particular spot?

We start by looking around. Usually after the first sampling or field survey, we’ve often found a reason to find and fill a second "bootle". To find the answers, we follow the signals that make their way upward. We chase gases, sample mineral- and thermal waters, study rocks and minerals, follow faults, investigate extreme microorganisms, build instruments, fly drones, run experiments and turn complex datasets into models.

Some of us hunt CO₂, H₂ and CH₄. Others track radon, groundwater, mineral reactions or microbial life. Some build sensors and reactors, some reconstruct hidden fluid pathways, and some make sure the rest of us actually make it back from the field.

<section class="about-workflow" aria-labelledby="about-workflow-title">
  <h2 id="about-workflow-title">From Field to Lab to Discovery</h2>
  <p>Explore how we follow a signal at the surface to investigate what’s happening below.</p>

  <details open>
    <summary>Field · Collect samples and measure on site</summary>
    <div class="about-workflow-body">
      <p>At springs, mofettas, caves and volcanic lakes, we collect samples and record the conditions around them. A gas measurement makes more sense when we know where it was taken and how it relates to nearby springs, soils and faults.</p>
      <a href="{{ '/research/' | relative_url }}">Explore the research projects</a>
    </div>
  </details>

  <details>
    <summary>Lab · Analyse samples and test ideas</summary>
    <div class="about-workflow-body">
      <p>We analyse gases, waters and minerals to compare their chemical signatures. Experiments help us examine how fluids react with rocks, while microbiological analyses help us study the organisms that live in these environments.</p>
      <a href="{{ '/protocols/' | relative_url }}">Explore the group’s protocols</a>
    </div>
  </details>

  <details>
    <summary>Discovery · Interpret the results</summary>
    <div class="about-workflow-body">
      <p>We bring field observations and lab results together to test where fluids came from, how they moved and what changed along the way. A model can point to the next place to sample or the next experiment to run.</p>
      <a href="{{ '/science/' | relative_url }}">Browse published findings and theses</a>
    </div>
  </details>
</section>

Our laboratory is wherever the Earth gives us a clue: mofettas, mineral springs, volcanic lakes, caves, fault zones, hydrothermal systems, ophiolites and other environments where deep processes leave a fingerprint at the surface.

What connects us is field-based science, curiosity and the belief that the most interesting questions usually sit between disciplines. Gases interact with waters, waters react with rocks, faults guide fluids, microbes take advantage of chemical energy, and all of these processes become pieces of the same puzzle.

From the Eastern Carpathians to volcanic islands and other tectonically active regions, we try to understand how fluids move through the Earth, how they interact with rocks and life, and what those interactions can tell us about the deeper geosphere.

**Different backgrounds. Different tools. Same curiosity.
Let’s see what the Earth is trying to tell us.**

<img src="{{ '/assets/img/uploads/galapagos.jpg' | relative_url }}" alt="A fumarolic field in Galápagos" width="100%">

<style>
  #about-us-and-who-we-are {
    color: #009de1;
  }

  .about-workflow {
    box-sizing: border-box;
    max-width: 50rem;
    margin: 2rem auto;
    padding-inline: 1.25rem;
    font: 400 1.0625rem / 1.875rem "Titillium Web", "Helvetica Neue", Helvetica, sans-serif;
    letter-spacing: .025rem;
  }

  @media (min-width: 37.5rem) {
    .about-workflow {
      font-size: 1.25rem;
    }
  }

  .post-content .about-workflow h2,
  .post-content .about-workflow p {
    padding-inline: 0;
  }

  .about-workflow details {
    margin: 0 0 .75rem;
    border: 1px solid rgba(95, 116, 105, .5);
    border-radius: .5rem;
  }

  .about-workflow summary {
    display: block;
    padding: .8rem 1rem;
    list-style: none;
    cursor: pointer;
    font: inherit;
  }

  .about-workflow summary::-webkit-details-marker {
    display: none;
  }

  .about-workflow summary::before {
    display: inline-block;
    box-sizing: border-box;
    width: .55em;
    height: .55em;
    margin-inline-end: .55em;
    border: 1px solid currentColor;
    vertical-align: .08em;
    content: "";
  }

  .about-workflow details[open] > summary::before {
    background: currentColor;
  }

  .about-workflow summary:focus-visible {
    outline: 2px solid currentColor;
    outline-offset: 3px;
  }

  .about-workflow-body {
    padding: 0 1rem 1rem;
  }

  .about-workflow .about-workflow-body p {
    margin: 0 0 .5rem;
  }
</style>
