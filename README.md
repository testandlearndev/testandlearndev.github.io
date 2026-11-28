# testandlearndev.github.io

Personal site + blog, built by GitHub Pages (Jekyll). No local build needed: push and it deploys.

## Add a post

Create `_posts/YYYY-MM-DD-short-name.md`:

```markdown
---
layout: post
title: "PPO: Proximal Policy Optimization"
series: "Policy Optimization"   # optional: groups posts on /blog/ and adds a series box
part: 2                          # order within the series
tags: [rl, ppo]
---

Text here. Inline math: \\( \pi_\theta(a\mid s) \\)   Display math:

$$
L^{CLIP}(\theta) = \mathbb E\big[\min(r_t A_t,\ \mathrm{clip}(r_t, 1-\epsilon, 1+\epsilon) A_t)\big]
$$
```

- Inline math: `\\( ... \\)`. Display math: `$$ ... $$` on its own lines.
- Images: put them in `assets/img/` and use `![alt](/assets/img/file.png)`.
- Drafts: keep unfinished posts in `_drafts/` (not published).
- A new series: just use a new `series:` name.

## Edit the About page

`index.md`. Site title/description: `_config.yml`.

## Preview locally (optional)

```bash
bundle install && bundle exec jekyll serve
```
