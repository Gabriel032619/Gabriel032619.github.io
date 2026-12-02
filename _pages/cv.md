---
layout: archive
title: "Curriculum Vitae"
permalink: /cv/
author_profile: false
redirect_from:
  - /resume
---

{% include base_path %}

<p class="archive-lead">Academic training and research output across computer science, cyber security, privacy and trust.</p>

<section class="cv-section" aria-labelledby="cv-education">
  <div class="cv-section__heading">
    <span>Education</span>
    <h2 id="cv-education">Academic background</h2>
  </div>
  <div class="cv-timeline">
    <article class="cv-timeline__item">
      <span class="cv-timeline__marker" aria-hidden="true"></span>
      <p class="cv-timeline__level">Postgraduate study</p>
      <h3>Cyber Security, Privacy and Trust</h3>
      <p>University of Edinburgh · Edinburgh, Scotland, United Kingdom</p>
    </article>
    <article class="cv-timeline__item">
      <span class="cv-timeline__marker" aria-hidden="true"></span>
      <p class="cv-timeline__level">Undergraduate study</p>
      <h3>Computer Science</h3>
      <p>University of Liverpool · Liverpool, England, United Kingdom</p>
    </article>
  </div>
</section>

<section class="cv-section" aria-labelledby="cv-publications">
  <div class="cv-section__heading">
    <span>Research</span>
    <h2 id="cv-publications">Publications</h2>
  </div>
  <ul class="cv-publications">{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
</section>

<section class="cv-contact" aria-labelledby="cv-contact-title">
  <div>
    <span>Contact</span>
    <h2 id="cv-contact-title">Academic profiles</h2>
  </div>
  <div>
    <a href="mailto:cyzhao.research@gmail.com">cyzhao.research@gmail.com</a>
    <a href="https://orcid.org/0009-0003-4637-3072">ORCID 0009-0003-4637-3072</a>
  </div>
</section>
