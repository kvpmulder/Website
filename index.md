---
layout: default
title: Home
# Photo strip under the introduction. Put your images in assets/img/ and set "image"
# (e.g. image: /assets/img/salamandra.jpg). Without an image a placeholder is shown.
photos:
  - { image: "", species: "Salamandra salamandra fastuosa", place: "Spain 2014", credit: "Guillermo Velo-Antón" }
  - { image: "", species: "Anolis porcatus", place: "Cuba 2012", credit: "Kevin Mulder" }
  - { image: "", species: "Pristimantis buckleyi", place: "Colombia 2017", credit: "Kevin Mulder" }
---

<section class="hero">
  <div class="hero-text">
    <p class="eyebrow">Amphibian genomics · Wildlife Health Ghent</p>
    <h1>Dr Kevin Patrick Mulder</h1>
    <p class="lead">FWO senior postdoctoral researcher at Ghent University, working on amphibian genomics.</p>
    <p class="hero-links">
      <a class="btn" href="{{ '/publications/' | relative_url }}">Publications</a>
      <a class="btn btn-ghost" href="mailto:{{ site.email }}">Get in touch</a>
    </p>
  </div>
  <div class="portrait placeholder" aria-label="Portrait placeholder"><span>Portrait</span></div>
</section>

<section class="prose">
  <h2>Welcome</h2>
  <p>Dear reader, welcome to my website! I am Dr Kevin Mulder, an FWO senior postdoctoral researcher at Ghent University, working on amphibian genomics. Please find more information on recent news and publications on the following pages.</p>
  <p>My research focuses on studying the many different levels of reptile and amphibian biodiversity using evolutionary theory and genetic tools. Past and current projects have focused on conservation genetics, the evolutionary history of species and understanding the genetic architecture of adaptive traits. I am also interested in developing and applying new genomic techniques and bioinformatic solutions, especially related to non-model species and large genomes.</p>
</section>

<section class="photo-strip">
  {% for p in page.photos %}
  <figure>
    {% if p.image != "" %}<img src="{{ p.image | relative_url }}" alt="{{ p.species }}">{% else %}<div class="placeholder"><span>Photo</span></div>{% endif %}
    <figcaption><em>{{ p.species }}</em> · {{ p.place }}<br><small>© {{ p.credit }}</small></figcaption>
  </figure>
  {% endfor %}
</section>

<section class="latest">
  <div class="latest-head"><h2>Latest news</h2><a href="{{ '/news/' | relative_url }}">All news →</a></div>
  <div class="latest-grid">{% for post in site.posts limit:3 %}{% include news-item.html short=true %}{% endfor %}</div>
</section>

<section class="contact-card">
  <div>
    <h2>Contact</h2>
    <p>{{ site.affiliation }}<br>{{ site.address | join: "<br>" }}</p>
  </div>
  <a class="btn" href="mailto:{{ site.email }}">{{ site.email }}</a>
</section>
