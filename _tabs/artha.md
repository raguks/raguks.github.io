---
title: "Artha | Resources"
icon: fas fa-briefcase
order: 1
---

# Artha | ಅರ್ಥ | Resources

Artha examines how people and institutions create, organize, use, and sustain material and professional value.

This domain includes:

- professional life and careers;
- management and organizations;
- enterprise and entrepreneurship;
- business and product thinking;
- markets and economic activity;
- personal and organizational finance;
- incentives and value creation;
- and the stewardship of resources.

Economics belongs primarily under Artha when the central question concerns markets, wealth, employment, trade, business, productivity, or resources.

When an economic question is mainly about justice, regulation, public responsibility, inequality, or social order, it belongs under Dharma.
---

## Articles in Artha

{% assign dharma_posts = site.categories['Artha'] | default: site.categories['Artha'] %}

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
  <p>No articles found under the Artha category yet.</p>
{% endif %}