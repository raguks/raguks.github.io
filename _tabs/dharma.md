---
title: "Dharma | Duties"
icon: fas fa-scale-balanced
order: 3
---

# Dharma | ಧರ್ಮ | Duties

Dharma examines what should guide individuals and institutions, what responsibilities arise from power and participation, and what enables society to endure.

This domain includes:

- ethics and responsibility;
- leadership and professional conduct;
- institutions and accountability;
- society and civic life;
- governance and public policy;
- law and justice;
- duties and rights;
- education as a social responsibility;
- cultural continuity;
- environmental responsibility;
- and the principles that sustain collective life.

## Nīti within Dharma

Nīti is the practical and strategic dimension of Dharma, not a separate publication domain.

It includes:

- leadership judgment;
- policy and statecraft;
- decision-making under constraints;
- professional conduct;
- negotiation;
- institutional strategy;
- and the practical application of principles under imperfect conditions.

Leadership belongs under Dharma when the central question concerns conduct, responsibility, power, institutions, society, or public life.

Leadership concerned mainly with professional growth, organizational performance, management, or enterprise value may belong under Artha.

Use `Niti` as a tag when practical judgment is an important secondary dimension.

---

## Articles in Dharma

{% assign dharma_posts = site.categories['Dharma'] | default: site.categories['dharma'] %}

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
  <p>No articles found under the Dharma category yet.</p>
{% endif %}