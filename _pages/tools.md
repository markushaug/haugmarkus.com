---
layout: default
title: tools
permalink: /tools/
nav: true
nav_order: 2
description: "Free, open-source security, privacy, and developer tools for macOS and more by Markus Haug: Glassgate, Enclave, ScreenPrivacy, Local LLM Proxy, and Open Factory Runtime."
---

<div class="chill-page">
  <section class="chill-page-hero">
    <h1 class="chill-page-title">Tools</h1>
    <p class="chill-page-sub">
      Free, open-source security, privacy, and developer tools for macOS and more.
    </p>
    <div class="tools-note">
      <p>All tools are open-source on GitHub (<a href="https://github.com/{{ site.github_username }}" target="_blank" rel="noopener noreferrer">@{{ site.github_username }}</a> &amp; <a href="https://github.com/glassgatehq" target="_blank" rel="noopener noreferrer">@glassgatehq</a>).</p>
      <p>Looking for older versions? Check out <strong>Releases</strong> on each tool's repository.</p>
    </div>
  </section>

  <hr class="chill-divider" aria-hidden="true">

  <section class="chill-section tools-list-section">
    <div class="tools-list">
      {%- for tool in site.data.tools.featured -%}
      <article class="tool-item">
        <div class="tool-left">
          <a
            href="{{ tool.download_url }}"
            {% if tool.download_external %}target="_blank" rel="noopener noreferrer"{% endif %}
            class="tool-icon-link"
            title="{{ tool.download_label }} {{ tool.name }}"
          >
            <span class="tool-icon-box tool-icon-box--{{ tool.icon_style }}">
              <img
                src="{{ tool.icon | relative_url }}"
                alt="{{ tool.name }} icon"
                class="tool-icon-img"
                loading="lazy"
              >
            </span>
          </a>

          <a
            href="{{ tool.download_url }}"
            {% if tool.download_external %}target="_blank" rel="noopener noreferrer"{% endif %}
            class="tool-download-btn"
          >
            {%- if tool.download_external -%}
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M7 17L17 7"/>
              <path d="M7 7h10v10"/>
            </svg>
            {%- else -%}
            <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M12 3v12"/>
              <path d="M7 10l5 5 5-5"/>
              <path d="M5 21h14"/>
            </svg>
            {%- endif -%}
            <span>{{ tool.download_label }}</span>
          </a>
        </div>

        <div class="tool-body">
          <div class="tool-head">
            <h2 class="tool-name">
              <a href="{{ tool.website_url | default: tool.github_url }}" target="_blank" rel="noopener noreferrer">{{ tool.name }}</a>
            </h2>
            <span class="tool-meta">{{ tool.version }} · {{ tool.platform }}</span>
          </div>

          <p class="tool-desc">{{ tool.description }}</p>

          {%- if tool.command -%}
          <div class="tool-cmd"><code>{{ tool.command }}</code></div>
          {%- endif -%}

          <div class="tool-links">
            {%- if tool.website_url -%}
            <a href="{{ tool.website_url }}" target="_blank" rel="noopener noreferrer" class="tool-link-primary">glassgate.org →</a>
            <span class="tool-link-dot" aria-hidden="true">·</span>
            <a href="{{ tool.github_url }}" target="_blank" rel="noopener noreferrer">GitHub</a>
            {%- else -%}
            <a href="{{ tool.github_url }}" target="_blank" rel="noopener noreferrer" class="tool-link-primary">GitHub →</a>
            {%- endif -%}
            {%- if tool.extra_links -%}
              {%- for extra in tool.extra_links -%}
              <span class="tool-link-dot" aria-hidden="true">·</span>
              <a href="{{ extra.url }}">{{ extra.label }}</a>
              {%- endfor -%}
            {%- endif -%}
            {%- if tool.releases_url -%}
            <span class="tool-link-dot" aria-hidden="true">·</span>
            <a href="{{ tool.releases_url }}" target="_blank" rel="noopener noreferrer">Releases</a>
            {%- endif -%}
          </div>

          {%- if tool.tags -%}
          <ul class="tool-tags" aria-label="Tags">
            {%- for tag in tool.tags -%}
            <li>{{ tag }}</li>
            {%- endfor -%}
          </ul>
          {%- endif -%}
        </div>
      </article>
      {%- endfor -%}
    </div>
  </section>
</div>

<style>
  .tools-note {
    margin-top: 1.15rem;
    padding-left: 0.85rem;
    border-left: 2px solid #e4e4e7;
  }

  .tools-note p {
    font-size: 0.88rem;
    line-height: 1.6;
    color: #71717a;
    margin: 0;
  }

  .tools-note p + p {
    margin-top: 0.25rem;
  }

  .tools-note strong {
    color: #3f3f46;
    font-weight: 600;
  }

  .tools-list-section {
    padding: 0.5rem 0 0;
  }

  .tools-list {
    display: flex;
    flex-direction: column;
  }

  .tool-item {
    display: grid;
    grid-template-columns: 108px 1fr;
    gap: 1.65rem;
    align-items: start;
    padding: 2rem 0;
    border-bottom: 1px solid #ececec;
  }

  .tool-item:last-child {
    border-bottom: 0;
    padding-bottom: 0.5rem;
  }

  .tool-left {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.6rem;
  }

  .tool-icon-link {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    text-decoration: none !important;
    transition: transform 0.18s ease;
  }

  .tool-icon-link:hover {
    transform: translateY(-2px);
    text-decoration: none !important;
  }

  .tool-icon-box {
    width: 84px;
    height: 84px;
    display: inline-flex;
    align-items: center;
    justify-content: center;
  }

  .tool-icon-img {
    display: block;
    object-fit: contain;
  }

  /* Optical normalization across native macOS icon padding styles */
  .tool-icon-box--padded .tool-icon-img {
    width: 84px;
    height: 84px;
  }

  .tool-icon-box--tight .tool-icon-img {
    width: 77px;
    height: 77px;
  }

  .tool-icon-box--square .tool-icon-img {
    width: 68px;
    height: 68px;
    border-radius: 16px;
    box-shadow: 0 3px 10px rgba(0, 0, 0, 0.14);
  }

  .tool-icon-box--light .tool-icon-img {
    width: 68px;
    height: 68px;
    border-radius: 16px;
    border: 1px solid rgba(109, 40, 217, 0.14);
    box-shadow: 0 3px 10px rgba(109, 40, 217, 0.08);
  }

  .tool-download-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0.35rem;
    width: 100%;
    padding: 0.36rem 0.7rem;
    font-size: 0.82rem;
    font-weight: 500;
    white-space: nowrap;
    color: #18181b !important;
    background: #fff;
    border: 1px solid #d4d4d8;
    border-radius: 6px;
    text-decoration: none !important;
    transition: border-color 0.15s ease, color 0.15s ease, background 0.15s ease;
  }

  .tool-download-btn svg {
    flex-shrink: 0;
  }

  .tool-download-btn:hover {
    border-color: #006cac;
    color: #006cac !important;
    background: rgba(0, 108, 172, 0.05);
    text-decoration: none !important;
  }

  .tool-body {
    min-width: 0;
    padding-top: 0.25rem;
  }

  .tool-head {
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    gap: 0.35rem 0.7rem;
    margin-bottom: 0.5rem;
  }

  .tool-name {
    font-size: 1.15rem;
    font-weight: 600;
    line-height: 1.3;
    margin: 0;
    color: #111;
  }

  .tool-name a {
    color: #111 !important;
    text-decoration: none;
  }

  .tool-name a:hover {
    color: #006cac !important;
    text-decoration: underline;
    text-decoration-style: dashed;
    text-underline-offset: 4px;
  }

  .tool-meta {
    font-family: ui-monospace, SFMono-Regular, "SF Mono", Menlo, monospace;
    font-size: 0.76rem;
    color: #71717a;
  }

  .tool-desc {
    font-size: 0.95rem;
    line-height: 1.65;
    color: #3f3f46;
    margin: 0 0 0.75rem;
  }

  .tool-cmd {
    margin: 0 0 0.75rem;
  }

  .tool-cmd code {
    display: inline-block;
    font-family: ui-monospace, SFMono-Regular, "SF Mono", Menlo, monospace;
    font-size: 0.8rem;
    color: #27272a;
    background: #f4f4f5;
    border: 1px solid #e4e4e7;
    border-radius: 5px;
    padding: 0.22rem 0.55rem;
  }

  .tool-links {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.45rem;
    font-size: 0.88rem;
  }

  .tool-link-primary {
    font-weight: 500;
  }

  .tool-link-dot {
    color: #a1a1aa;
  }

  .tool-tags {
    list-style: none;
    padding: 0;
    margin: 0.85rem 0 0;
    display: flex;
    flex-wrap: wrap;
    gap: 0.35rem;
  }

  .tool-tags li {
    font-family: ui-monospace, SFMono-Regular, "SF Mono", Menlo, monospace;
    font-size: 0.71rem;
    color: #71717a;
    background: #fafafa;
    border: 1px solid #e4e4e7;
    border-radius: 999px;
    padding: 0.14rem 0.52rem;
    line-height: 1.3;
  }

  @media (max-width: 560px) {
    .tool-item {
      grid-template-columns: 94px 1fr;
      gap: 1rem;
      padding: 1.5rem 0;
    }

    .tool-icon-box {
      width: 68px;
      height: 68px;
    }

    .tool-icon-box--padded .tool-icon-img {
      width: 68px;
      height: 68px;
    }

    .tool-icon-box--tight .tool-icon-img {
      width: 62px;
      height: 62px;
    }

    .tool-icon-box--square .tool-icon-img,
    .tool-icon-box--light .tool-icon-img {
      width: 55px;
      height: 55px;
      border-radius: 13px;
    }

    .tool-download-btn {
      font-size: 0.76rem;
      gap: 0.28rem;
      padding: 0.32rem 0.5rem;
    }
  }
</style>
