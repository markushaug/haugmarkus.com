---
layout: default
title: about
permalink: /about/
nav: true
nav_order: 1
description: "About Markus Haug (@markushaug_): cloud architectures, container platforms, CAP, SAP HANA, and lead engineer and product owner for agentic AI infrastructure at SAP."
---

<div class="chill-page">
  <section class="chill-page-hero">
    <h1 class="chill-page-title">About</h1>
    <p class="chill-page-sub">
      A bit more about what I build, speak about, and spend my time on.
    </p>
  </section>

  <hr class="chill-divider" aria-hidden="true">

  <section class="chill-section">
    <div class="about-split">
      <div class="about-photo-col">
        <img
          src="{{ '/assets/img/markus_haug.jpeg' | relative_url }}"
          alt="{{ site.first_name }} {{ site.last_name }}"
          class="about-photo"
        >
      </div>

      <div class="about-copy">
        <p>
          I enjoy coding and building software that holds up in the real world. Whether it's cloud infrastructure, developer platforms, or AI systems, I'm happiest close to the architecture and the code.
        </p>
        <p>
          Since May 2020, I've been at <a href="https://sap.com" target="_blank" rel="noopener noreferrer">SAP</a>. Much of my work sits deep in cloud architectures, container platforms, and developer frameworks, working hands-on across <a href="https://www.sap.com/products/technology-platform.html" target="_blank" rel="noopener noreferrer">SAP BTP</a>, <a href="https://www.cloudfoundry.org/" target="_blank" rel="noopener noreferrer">Cloud Foundry</a>, <a href="https://kubernetes.io/" target="_blank" rel="noopener noreferrer">Kubernetes</a>, <a href="https://kyma-project.io/" target="_blank" rel="noopener noreferrer">Kyma</a> (Kubernetes plus a rich cloud-native ecosystem around it), and <a href="https://cap.cloud.sap/docs/" target="_blank" rel="noopener noreferrer">CAP</a>. Earlier on, I also worked heavily with in-memory databases (<a href="https://www.sap.com/products/technology-platform/hana.html" target="_blank" rel="noopener noreferrer">SAP HANA</a>), IoT, and ABAP, sharing that expertise in customer trainings worldwide and giving conference talks and live demos to activate the developer ecosystem.
        </p>
        <p>
          Lately, I'm focused on agentic AI platforms, agent builders, and agent runtimes. I work as the lead engineer and product owner for an internal agentic authoring infrastructure: a fleet of specialized agents helping thousands of subject matter experts collaborate, build, and maintain technical content for <a href="https://learning.sap.com" target="_blank" rel="noopener noreferrer">learning.sap.com</a> (serving a pretty massive global audience). On the product side, I also work closely around SAP's <a href="https://www.sap.com/products/artificial-intelligence/ai-assistant.html" target="_blank" rel="noopener noreferrer">Business AI and Joule</a> ecosystem, including agent studios, custom AI agents, and agent governance.
        </p>
        <p>
          Outside of SAP, I build <a href="{{ '/tools/' | relative_url }}">open-source security and developer tools for macOS</a> and write occasionally. Feel free to check out <a href="{{ '/my-work-at-sap/' | relative_url }}">my work at SAP</a>, or browse my <a href="{{ '/teaching/' | relative_url }}">courses</a> and <a href="{{ '/blog/' | relative_url }}">blogs</a>.
        </p>
      </div>
    </div>
  </section>

  <hr class="chill-divider" aria-hidden="true">

  <section class="chill-section" style="padding-bottom: 0;">
    <p class="chill-eyebrow">Say hi</p>
    <p class="about-connect-copy">
      Best places to reach me are <a href="https://x.com/{{ site.x_username }}" target="_blank" rel="noopener noreferrer">X (@{{ site.x_username }})</a>, <a href="https://www.linkedin.com/in/{{ site.linkedin_username }}" target="_blank" rel="noopener noreferrer">LinkedIn</a>, or <a href="https://github.com/{{ site.github_username }}" target="_blank" rel="noopener noreferrer">GitHub</a>, or unlock my email below.
    </p>
    <div class="wwm-cta-row">
      {% include antibot_email.html %}
    </div>
  </section>
</div>

<style>
  .about-split {
    display: flex;
    align-items: flex-start;
    gap: 2rem;
  }

  .about-photo-col {
    flex-shrink: 0;
    width: 185px;
  }

  .about-photo {
    width: 100%;
    height: auto;
    border-radius: 10px;
    border: 1px solid rgba(0, 0, 0, 0.08);
    display: block;
  }

  .about-copy {
    flex: 1;
    min-width: 0;
  }

  .about-copy p {
    font-size: 0.98rem;
    line-height: 1.7;
    color: #3f3f46;
    margin: 0 0 1rem;
  }

  .about-copy p:last-child {
    margin-bottom: 0;
  }

  .about-connect-copy {
    font-size: 0.96rem;
    line-height: 1.65;
    color: #52525b;
    margin: 0 0 1.25rem;
  }

  @media (max-width: 640px) {
    .about-split {
      flex-direction: column;
      gap: 1.5rem;
    }

    .about-photo-col {
      width: 140px;
    }
  }
</style>
