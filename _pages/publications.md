---
layout: default
permalink: /blog/
title: blog
description: Technical blog posts and developer guides by Markus Haug on SAP BTP, cloud-native engineering, CAP, and ABAP.
nav: true
nav_order: 2
---

<div class="chill-page">
  <section class="chill-page-hero">
    <h1 class="chill-page-title">Blog</h1>
    <p class="chill-page-sub">
      Technical posts and developer guides written for the SAP Community, in chronological order.
    </p>
  </section>

  <hr class="chill-divider" aria-hidden="true">

  <div class="blogs">
    {% bibliography -f {{ site.scholar.bibliography }} %}
  </div>
</div>
