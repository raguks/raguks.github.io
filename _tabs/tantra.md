---
title: "Tantra | Tech"
icon: fas fa-gears
order: 2
---

# Tantra | ತಂತ್ರ | Technology

Tantra examines how systems work, how they fail, and how they can be designed, constructed, operated, or transformed.

This domain includes:

- engineering and technology;
- software and architecture;
- computation and artificial intelligence;
- systems thinking;
- tools and techniques;
- automation;
- operational methods;
- design and implementation;
- and constructed technical systems.

Science belongs primarily under Jñāna when the central question concerns understanding reality or establishing knowledge.

Scientific tools, computational methods, engineered instruments, and practical applications belong under Tantra.
---

## Articles in Tantra

{% assign dharma_posts = site.categories['Tantra'] | default: site.categories['Tantra'] %}

{% if dharma_posts and dharma_posts.size > 0 %}
  <div id="post-list" class="flex-grow-1 px-xl-1 mt-4">
    {% for post in dharma_posts %}
      <article class="card-wrapper card">
        <a href="{{ post.url | relative_url }}" class="post-preview row g-0 flex-md-row-reverse">
          <div class="col-md-12">
            <div class="card-body d-flex flex-column">
              <h1 class="card-title my-2 mt-md-0">{{ post.title }}</h1>
              <div class="card-text content mt-0 mb-3">
                <p>
                  {% if post.description %}
                    {{ post.description }}
                  {% else %}
                    {{ post.content | strip_html | truncate: 200 }}
                  {% endif %}
                </p>
              </div>
              <div class="post-meta flex-grow-1 d-flex align-items-end">
                <div class="me-auto">
                  <i class="far fa-calendar fa-fw me-1"></i>
                  <span>{{ post.date | date: "%b %-d, %Y" }}</span>
                </div>
              </div>
            </div>
          </div>
        </a>
      </article>
    {% endfor %}
  </div>
{% else %}
  <p>No articles found under the tantra category yet.</p>
{% endif %}