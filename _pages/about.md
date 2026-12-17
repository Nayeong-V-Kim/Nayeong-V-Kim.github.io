---
permalink: /
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a Research Scientist in the Multimodal Model Lab at Huawei Singapore Research Center. My work focuses on reference-to-video generation and post-training of video foundation models. I’m also interested in exploring the connections between world models and video generation, particularly how they learn to represent the physical world (see [our recent work](https://openreview.net/forum?id=KJxKpYhlT4)).

I received my Ph.D. in Computer Science and Engineering from [POSTECH](https://www.postech.ac.kr/eng/), where I was advised by [Prof. Suha Kwak](https://suhakwak.github.io/) in the [Computer Vision Lab](https://cvlab.postech.ac.kr/). My doctoral research focused on making vision models more robust by reducing their reliance on spurious correlations.

{% include base_path %}

## Work experience
* Jun 2025 – present: Research Scientist, Multimodal Model Lab, Huawei Singapore Research Center
* Mar 2024 – May 2024: Visiting Researcher, University of Tübingen
  * Host: [Prof. Seong Joon Oh](https://seongjoonoh.com/)
* Jan 2018 – Feb 2018: Research Intern, Samsung Electronics
* Mar 2017 – Sep 2017: Research Intern, Exem

## Publications

{% for post in site.publications reversed %}
<div class="publication-entry" style="display: flex; gap: 16px; align-items: flex-start; margin-bottom: 1.75em;">
  {% if post.teaser %}
  <img src="{{ post.teaser }}" alt="" style="width: 110px; height: auto; border-radius: 4px; flex-shrink: 0;">
  {% endif %}
  <div>
    <h3 style="margin: 0 0 4px; font-size: 1.05em;">
      {% if post.paperurl %}<a href="{{ post.paperurl }}">{{ post.title }}</a>{% else %}{{ post.title }}{% endif %}
    </h3>
    <p style="margin: 0 0 2px; font-size: 0.92em;">
      {% for author in post.authors %}{% if author contains "Nayeong Kim" %}<strong>{{ author }}</strong>{% else %}{{ author }}{% endif %}{% unless forloop.last %}, {% endunless %}{% endfor %}
    </p>
    {% if post.author_note %}
    <p style="margin: 0 0 4px; font-size: 0.75em; opacity: 0.75;">{{ post.author_note }}</p>
    {% endif %}
    <p style="margin: 0 0 4px; font-size: 0.88em; opacity: 0.75;">
      {% if post.venue_abbr %}
        <em>{% include publication-venue.html %}</em>
      {% else %}
        {% include publication-venue.html %}
      {% endif %}
    </p>
    {% if post.workshop %}
    <p style="margin: 0 0 4px; font-size: 0.88em; opacity: 0.75;"><em>{{ post.workshop }}</em></p>
    {% endif %}
    {% if post.paperurl or post.arxivurl or post.codeurl or post.projecturl %}
    <p style="margin: 0; font-size: 0.85em;">
      [ {% if post.paperurl %}<a href="{{ post.paperurl }}">Paper</a>{% endif %}{% if post.arxivurl %}{% if post.paperurl %} / {% endif %}<a href="{{ post.arxivurl }}">arXiv</a>{% endif %}{% if post.codeurl %} / <a href="{{ post.codeurl }}">Code</a>{% endif %}{% if post.projecturl %} / <a href="{{ post.projecturl }}">Project</a>{% endif %} ]
    </p>
    {% endif %}
  </div>
</div>
{% endfor %}

## Education

* Ph.D. in Computer Science and Engineering, POSTECH, Feb 2025, advised by Prof. Suha Kwak
* B.S. in Computer Science and Engineering, POSTECH, 2017

## Talks

<ul>
{% for post in site.talks reversed %}
  <li>
    <a href="{{ post.url | prepend: site.baseurl }}">{{ post.title }}</a>
    <p class="archive__item-excerpt">{{ post.type }} at {{ post.venue }}, {{ post.date | date: "%b %Y" }}</p>
  </li>
{% endfor %}
</ul>

## Awards
* Qualcomm Innovation Fellowship, 2023
* Samsung Strategy and Innovation Paper Award, 2023
* BK21 Best Paper Award, 2023

## Professional service
* Reviewer: NeurIPS, ICML, ICLR, CVPR, ECCV, ICCV, AAAI, WACV, ACCV, IJCV
