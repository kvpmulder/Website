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

<p class="eyebrow eyebrow-wide">Evolutionary genomics · Amphibians and reptiles · Adaptation · Conservation genomics</p>
<section class="hero">
  <div class="hero-text">
    <h1>Dr. Kevin P. Mulder</h1>
    <p class="lead">Evolutionary biologist using genomics to study adaptation, disease and conservation in amphibians and reptiles.</p>
    <div class="hero-welcome">
    <p>I am an evolutionary biologist who uses genomic tools to understand how amphibians and reptiles respond to the pressures of the Anthropocene. My work covers both hosts and pathogens: from the genetic basis of resistance to chytrid fungi, to local adaptation, conservation genomics and the evolutionary history of amphibians and reptiles. I also develop genomic methods for non-model species, large genomes and difficult samples.</p>
    <p>I am currently an FWO senior postdoctoral fellow at Wildlife Health Ghent (Ghent University), and work with a broad network of collaborators across Europe, the Americas and Asia, as well as with both local and international conservation agencies and NGOs.</p>
    <p>If you see any overlap with my research and want to collaborate, please feel free to <a href="mailto:{{ site.email }}">get in touch</a>. Anyone interested in genotyping chytrids using our Bd- and Bsal-specific sequence capture arrays is also very welcome to reach out.</p>
  </div>
  </div>
  <div class="hero-side">
    {% if page.portrait and page.portrait != "" %}<img class="portrait" src="{{ page.portrait | relative_url }}" alt="Kevin Mulder">{% else %}<div class="portrait placeholder" aria-label="Portrait placeholder"><span>Portrait</span></div>{% endif %}
    <p class="hero-links">
      <a class="btn" href="{{ '/publications/' | relative_url }}">Publications</a>
      <a class="btn btn-ghost" href="mailto:{{ site.email }}">Get in touch</a>
    </p>
    <p class="profile-links">
      <a href="https://scholar.google.com/citations?user=3JbGKMQAAAAJ&hl=en">Google Scholar ↗</a>
      <a href="https://www.researchgate.net/profile/Kevin_Mulder">ResearchGate ↗</a>
    </p>
  </div>
</section>

<section class="latest">
  <div class="latest-head"><h2>Latest news</h2><a href="{{ '/news/' | relative_url }}">All news →</a></div>
  <div class="latest-grid">{% for post in site.posts limit:3 %}{% include news-item.html short=true %}{% endfor %}</div>
</section>

<section class="contact-card">
  <div>
    <h2>Contact</h2>
    <p>Wildlife Health Ghent<br>Faculty of Veterinary Sciences, Ghent University<br>{{ site.address | join: ", " }}</p>
  </div>
  <div class="contact-emails">
    <a class="btn" href="mailto:{{ site.email }}">{{ site.email }}</a>
    <a class="btn" href="mailto:kevin.mulder@ugent.be">kevin.mulder@ugent.be</a>
  </div>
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
