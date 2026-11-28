---
layout: default
title: About
math: false
---

# Hi, I'm Jay

I work on **reinforcement learning, sequential decision-making, and optimization under uncertainty**.
My path into this started in engineering physics and ran through industrial optimization; this site is
where I write things out carefully: derivations, intuitions, and the details papers skip.

## Background

- **Bloom Energy** (2016–2022): Staff Engineer, Data Science (Advanced Process Control). Started in the
  Modeling team; built Gurobi-based optimization and fault-detection pipelines for fuel-cell systems.
- **KAIST**: M.Sc. Mechanical Engineering, focus on computational physics.
- **IIT Guwahati**: B.Tech. Mechanical Engineering.

## Interests

Policy-gradient and trust-region methods · constrained / safe RL · stochastic optimization · decision-making
under uncertainty.

## Recent writing

<ul class="post-list">
{% for post in site.posts limit:5 %}
  <li><time>{{ post.date | date: "%b %-d, %Y" }}</time><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>

[All posts &rarr;]({{ '/blog/' | relative_url }})
