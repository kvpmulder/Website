---
layout: default
title: Home
# Your portrait photo (in assets/img/)
portrait: "/assets/img/portrait.png"
# Banner photos at the bottom of the home page, one at a time.
# Add fit: "contain" to a photo to show it whole instead of filling the strip. Put your images in assets/img/ and set "image"
# (e.g. image: /assets/img/salamandra.jpg). Without an image a placeholder is shown.
photos:
  - { image: "/assets/img/banner-1-salamandra-spain-2014.jpg", species: "Salamandra salamandra fastuosa", place: "Spain 2014", credit: "Guillermo Velo-Antón", fit: "contain" }
  - { image: "/assets/img/banner-2-anolis-cuba-2012.jpg", species: "Anolis porcatus", place: "Cuba 2012", credit: "Kevin Mulder" }
  - { image: "/assets/img/banner-3-pristimantis-colombia-2017.jpg", species: "Pristimantis buckleyi", place: "Colombia 2017", credit: "Kevin Mulder" }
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
    <p class="profile-links">
      <a href="https://scholar.google.com/citations?user=3JbGKMQAAAAJ&hl=en">Google Scholar ↗</a>
      <a href="https://www.researchgate.net/profile/Kevin_Mulder">ResearchGate ↗</a>
    </p>
  </div>
  {% if page.portrait and page.portrait != "" %}<img class="portrait" src="{{ page.portrait | relative_url }}" alt="Kevin Mulder">{% else %}<div class="portrait placeholder" aria-label="Portrait placeholder"><span>Portrait</span></div>{% endif %}
</section>

<section class="prose">
  <h2>Welcome</h2>
  <p>Dear reader, welcome to my website! I am Dr Kevin Mulder, an FWO senior postdoctoral researcher at Ghent University, working on amphibian genomics. Please find more information on recent news and publications on the following pages.</p>
  <p>My research focuses on studying the many different levels of reptile and amphibian biodiversity using evolutionary theory and genetic tools. Past and current projects have focused on conservation genetics, the evolutionary history of species and understanding the genetic architecture of adaptive traits. I am also interested in developing and applying new genomic techniques and bioinformatic solutions, especially related to non-model species and large genomes.</p>
</section>

<section class="latest">
  <div class="latest-head"><h2>Latest news</h2><a href="{{ '/news/' | relative_url }}">All news →</a></div>
  <div class="latest-grid">{% for post in site.posts limit:3 %}{% include news-item.html short=true %}{% endfor %}</div>
</section>

<section class="contact-card">
  <div>
    <h2>Contact</h2>
    <p class="collab">Open to collaborations. Feel free to get in touch!</p>
    <p>{{ site.affiliation }}<br>{{ site.address | join: "<br>" }}</p>
  </div>
  <a class="btn" href="mailto:{{ site.email }}">{{ site.email }}</a>
</section>

<section class="banner" aria-label="Fieldwork photos">
  <div class="banner-track">
  {% for p in page.photos %}
    <figure>
      <img src="{{ p.image | relative_url }}" alt="{{ p.species }}"{% if p.fit %} style="object-fit: {{ p.fit }}"{% endif %}>
      <figcaption><em>{{ p.species }}</em> · {{ p.place }} · © {{ p.credit }}</figcaption>
    </figure>
  {% endfor %}
  </div>
</section>
<script>
(function () {
  var track = document.querySelector('.banner-track');
  if (!track) return;
  var n = track.children.length, i = 0;
  if (window.matchMedia('(prefers-reduced-motion: reduce)').matches || n < 2) return;
  setInterval(function () {
    i = (i + 1) % n;
    track.style.transform = 'translateX(' + (-100 * i) + '%)';
  }, 10000);
})();
</script>
