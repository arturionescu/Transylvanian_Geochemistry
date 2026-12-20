---
layout: page
menu: false
date:
title: Protocols
permalink: /protocols/
description: Field and sampling protocols for everyone!
---

# Field and sampling protocols for everyone!

Good science starts with good sampling.

Six months after a field trip, a colleague opens the sample box. There are two bottles from the same spring, collected on the same day. Which one goes to the isotope laboratory? And where did we write down how we preserved it?

We wrote these guides with both ends of that journey in mind. They cover water, gases, rocks, sediments and samples for microbiological analysis, along with field measurements, transport and record keeping.

At the Transylvanian Geochemistry Research Group, we are developing a collection of practical protocols to make fieldwork, sampling, preservation and data collection more consistent, reproducible and safe. These resources are built from our own field experience and are designed for students, researchers and collaborators working with natural fluids, gases, rocks, sediments and microbial systems.

Our protocols cover the entire journey from the field to the laboratory: how to collect water and gas samples, measure soil-gas and diffuse emissions, preserve samples for chemical, isotopic and microbiological analyses, record metadata, transport samples correctly and work safely in challenging environments.

The aim is simple:<br>
**make reliable methods easier to understand,**<br>
**easier to teach and easier to reproduce.**<br>
Below you can explore our growing collection of field and laboratory protocols.<br>
They are continuously updated as we test new methods,<br>
learn from collaborators and gain experience in new environments.

**Measure carefully. Sample consistently.**<br>
**Record everything, but most importantly,**<br>
**get back from the field safely.**

{% capture handbook_records -%}
methods|Fieldwork Guide|1_TGRG_Fieldwork_Expedition_Guidelines_V1.pdf
methods|General Handbook|2_TGRG_handbook_V2.pdf
methods|Sampling Handbook|3_TGRG_Sampling_Handbook_V2.pdf
safety|Field Safety Handbook|4_TGRG_Field_Safety_Handbook_V1.pdf
safety|Medical Kits|5_TGRG_Field_Medical_Kits_V1.pdf
safety|Cold Weather Guide|6_TGRG_Cold_Weather_Calorie_and_Snack_Guide_V1.pdf
{%- endcapture %}
{% assign handbooks = handbook_records | newline_to_br | split: '<br />' %}
{% assign viewer = '/assets/pdfjs/web/viewer.html' | relative_url %}

<div class="tgrg-protocols">
  <nav aria-label="On this page" class="protocol-nav">
    <a href="#sampling-methods">Fieldwork and sampling</a>
    <a href="#field-preparation">Safety and field preparation</a>
    <a href="#field-tools">Field tools</a>
  </nav>

  {% assign groups = 'methods|safety' | split: '|' %}
  {% for group in groups %}
    {% if group == 'methods' %}
      {% assign heading = 'Fieldwork and sampling' %}
      {% assign section_id = 'sampling-methods' %}
    {% else %}
      {% assign heading = 'Safety and field preparation' %}
      {% assign section_id = 'field-preparation' %}
    {% endif %}
    <section aria-labelledby="{{ section_id }}">
      <h2 id="{{ section_id }}">{{ heading }}</h2>
      <div class="protocol-library">
        {% for record in handbooks %}
          {% assign fields = record | strip | split: '|' %}
          {% if fields[0] == group %}
            {% assign title = fields[1] %}
            {% assign file = '/assets/pdf/' | append: fields[2] | relative_url %}
            <article class="protocol-card">
              <h3>{{ title | escape }}</h3>
              <div class="protocol-actions">
                <a href="{{ viewer }}?file={{ file | url_encode }}" aria-label="Open {{ title | escape }} in the PDF reader">Open PDF reader</a>
                <a href="{{ file }}" download aria-label="Download {{ title | escape }}">Download PDF</a>
              </div>
              <details class="protocol-preview" hidden>
                <summary>Read online here<span class="protocol-visually-hidden">: {{ title | escape }}</span></summary>
                <iframe class="protocol-viewer"
                        data-src="{{ viewer }}?file={{ file | url_encode }}"
                        title="{{ title | escape }} PDF"
                        allowfullscreen></iframe>
              </details>
            </article>
          {% endif %}
        {% endfor %}
      </div>
    </section>
  {% endfor %}

  <section aria-labelledby="field-tools">
    <h2 id="field-tools">Field tools</h2>
    <noscript><p>Enable JavaScript to use the sample ID builder.</p></noscript>
    <div class="protocol-library" id="protocol-tools" hidden>
      <form class="protocol-card" id="sample-label">
        <h3>Sample ID builder</h3>
        <label for="sample-expedition">Expedition code (ExpID)</label>
        <input id="sample-expedition" name="expedition" type="text" pattern="[A-Za-z0-9]+"
               placeholder="ITA24" autocapitalize="characters" required>
        <label for="sample-site">Site code (SiteID)</label>
        <input id="sample-site" name="site" type="text" pattern="[A-Za-z0-9]+"
               placeholder="MLV" autocapitalize="characters" required>
        <label for="sample-date">Collection date</label>
        <input id="sample-date" name="date" type="date" max="9999-12-31" required>
        <label for="sample-type">Sample type</label>
        <select id="sample-type" name="type" required>
          <option value="">Select a sample type</option>
          <option value="F">F · Fluid</option>
          <option value="S">S · Sediment</option>
          <option value="SS">SS · Soils</option>
          <option value="G">G · Gas</option>
          <option value="DG">DG · Dissolved gas</option>
          <option value="B">B · Biofilm</option>
          <option value="R">R · Rock</option>
        </select>
        <button type="submit">Generate IDs</button>
        <output for="sample-expedition sample-site sample-date sample-type"
                aria-live="polite"></output>
        <p>Samples with the same site, date and type share a compact label. Use your field log to distinguish repeat collections and aliquots.</p>
      </form>
    </div>
  </section>
</div>

<style>
  .tgrg-protocols {
    box-sizing: border-box;
    max-width: 50rem;
    margin: 2rem auto;
    padding-inline: 1.25rem;
    font: 400 1.0625rem / 1.875rem "Titillium Web", "Helvetica Neue", Helvetica, sans-serif;
  }

  .post-content .tgrg-protocols h2,
  .post-content .tgrg-protocols h3,
  .post-content .tgrg-protocols p {
    padding: 0;
  }

  .post-content .tgrg-protocols h2 {
    margin: 1.75rem 0 .75rem;
  }

  .post-content .tgrg-protocols h3 {
    margin: 0;
    font-size: 1.125rem;
  }

  .post-content .tgrg-protocols p {
    margin: .25rem 0;
  }

  .protocol-nav,
  .protocol-actions {
    display: flex;
    flex-wrap: wrap;
    gap: .25rem 1rem;
  }

  .protocol-library {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 14rem), 1fr));
    gap: .75rem;
  }

  .protocol-library[hidden],
  .protocol-preview[hidden] {
    display: none;
  }

  .protocol-card {
    min-width: 0;
    padding: .875rem;
    border: 1px solid rgba(95, 116, 105, .5);
    border-radius: .5rem;
  }

  .protocol-card:has(.protocol-preview[open]) {
    grid-column: 1 / -1;
  }

  .protocol-preview {
    margin-top: .5rem;
  }

  .protocol-preview summary {
    cursor: pointer;
  }

  .protocol-viewer {
    display: block;
    width: 100%;
    height: min(75vh, 52rem);
    min-height: 20rem;
    border: 0;
  }

  .protocol-visually-hidden {
    position: absolute;
    width: 1px;
    height: 1px;
    clip-path: inset(50%);
    overflow: hidden;
    white-space: nowrap;
  }

  .protocol-card label,
  .protocol-card output {
    display: block;
    margin-top: .5rem;
  }

  .protocol-card input,
  .protocol-card select,
  .protocol-card button {
    box-sizing: border-box;
    max-width: 100%;
    padding: .3rem .6rem;
    border: 1px solid currentColor;
    border-radius: .25rem;
    color: inherit;
    background: transparent;
    font: inherit;
  }

  .protocol-card input,
  .protocol-card select {
    width: 100%;
  }

  .protocol-card button {
    margin-top: .75rem;
    cursor: pointer;
  }

  .protocol-card output {
    font-weight: 700;
    overflow-wrap: anywhere;
    white-space: pre-line;
  }

  .protocol-card output:empty {
    display: none;
  }
</style>

<script>
  (() => {
    const tools = document.getElementById("protocol-tools");
    const labelForm = document.getElementById("sample-label");
    const output = labelForm.querySelector("output");

    for (const preview of document.querySelectorAll(".protocol-preview")) {
      const frame = preview.querySelector("iframe");
      preview.addEventListener("toggle", () => {
        if (preview.open && !frame.hasAttribute("src")) {
          frame.src = frame.dataset.src;
        }
      });
      preview.hidden = false;
    }

    labelForm.addEventListener("submit", (event) => {
      event.preventDefault();
      const { expedition, site, date, type } = labelForm.elements;
      const siteCode = site.value.toUpperCase();
      const day = date.value.slice(2).replace(/-/g, "");
      const collectionID = `${siteCode}_${day}`;
      const sampleID = `${collectionID}_${type.value}`;
      output.value = [
        `Full record: ${expedition.value.toUpperCase()}_${sampleID}`,
        `Compact label: ${siteCode}${day}${type.value}`,
        `CollectionID: ${collectionID}`,
        `SampleID: ${sampleID}`,
      ].join("\n");
    });

    labelForm.addEventListener("input", () => { output.value = ""; });

    tools.hidden = false;
  })();
</script>
