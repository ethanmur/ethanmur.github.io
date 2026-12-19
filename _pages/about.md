---
permalink: /
title: "Home"
hide_title: true
author_profile: true
---

<p class="landing-blurb">Working at the intersection of atmospheric observations and modeling, improving severe weather prediction</p>

{% assign latest = site.data.news | first %}
{% if latest %}
<aside class="landing-news">
  <span class="landing-news__label">{{ latest.label }}</span>
  <span class="landing-news__date">{{ latest.date | date: "%B %-d, %Y" }}</span>
  <span class="landing-news__text">{{ latest.text }} <a href="{{ latest.url }}">Read more</a></span>
</aside>
{% endif %}

<div class="landing-mosaic">
  <figure class="tile--hero tile--sky"><img src="/images/landing-page/torus-convection.jpg" alt="A towering cumulonimbus cloud seen from an aircraft window"></figure>
  <figure class="tile--tall tile--balloon"><img src="/images/landing-page/wx-balloon.jpg" alt="Two people preparing to launch a weather balloon on a grassy coastal bluff"></figure>
  <figure class="tile--wide"><img src="/images/landing-page/magpie-boat.JPG" alt="Atmospheric instruments mounted on the bow of a research boat"></figure>
  <figure class="tile--wide"><img src="/images/landing-page/goes-itcz-sal.png" alt="Satellite view of tropical convection and a large storm system over the Atlantic"></figure>
  <figure class="tile--full tile--fit"><img src="/images/landing-page/crl-vs-tdr.png" alt="Tail Doppler radar reflectivity and cloud lidar power cross-sections through a tropical cyclone"></figure>
</div>

<p class="landing-links-title">Explore the site</p>

<ul class="landing-links">
  <li><a href="/about/">About</a>: background and interests</li>
  <li><a href="/blog/">Blog Posts</a>: recent writing</li>
  <li><a href="/live-data/">Live Data</a>: tropical cyclone and precipitation plots (coming soon)</li>
  <li><a href="/cv/">CV</a>: resume, CV, publications and dissertation</li>
  <li><a href="/current-research/">Current Research</a>: overviews of my graduate work</li>
  <li><a href="/field-campaigns/">Field Campaigns</a>: flights and deployments</li>
</ul>

<p class="landing-contact">Contact: <a href="mailto:Ethan.Murray@noaa.gov">Ethan.Murray@noaa.gov</a></p>
