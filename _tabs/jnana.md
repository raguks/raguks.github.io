---
title: "Jñāna | Inquiry"
icon: fas fa-book-open
order: 4
---

# Jñāna | ಜ್ಞಾನ | Inquiry

Jñāna examines what we know, how we know it, what our concepts represent, and how different traditions of inquiry illuminate reality.

This domain includes:

- science and mathematics;
- philosophy and epistemology;
- history and intellectual history;
- language and linguistics;
- civilization and culture;
- traditional knowledge systems;
- conceptual inquiry;
- research;
- interpretation of texts;
- and the foundations of human understanding.

Science belongs under Jñāna because its primary purpose is to develop, test, and refine knowledge.

The engineering applications of science belong under Tantra. The social responsibilities arising from science belong under Dharma. The commercial organization of science may belong under Artha.
---

## Articles in Dharma

{% assign dharma_posts = site.categories['Jñāna'] | default: site.categories['Jñāna'] %}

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
  <p>No articles found under the Jñāna category yet.</p>
{% endif %}