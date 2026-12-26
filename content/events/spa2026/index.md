---
title: Neural Likelihood for Spatial Transport Error Models with Applications to Aerosol Parameter Constraints

reading_time: false
event: 45th Conference on Stochastic Processes and their Applications
event_url: https://events.ces.scl.cornell.edu/event/spa2026/summary

location: Cornell University
address:
  # street: 450 Serra Mall
  city: Ithaca
  region: NY
  # postcode: '94305'
  # country: United States

summary: Presented at the Machine Learning for Intractable Stochastic Processes topics session at the 45th Conference on Stochastic Processes and their Applications 2026.
abstract: 'Complex simulators of physical processes are used increasingly often for scientific applications. We propose a novel spatiotemporal modeling framework that models spatial transport errors as random transport maps that capture spatial distortions. Our method generates plausible transport maps using convex Gaussian processes that preserve the spatial structure of the simulation. However, using this shape-constrained process results in a challenging likelihood-free inference problem, which we overcome using exact Hamiltonian Monte Carlo sampling and Neural likelihood techniques. We apply our methodology to the UKESM1 climate model and remotely sensed aerosol observations.'

# Talk start and end times.
#   End time can optionally be hidden by prefixing the line with `#`.
date: '2026-06-18T14:00:00Z'
date_end: #'2030-06-01T15:00:00Z'
all_day: true

# Schedule page publish date (NOT talk date).
publishDate: '2026-06-15T00:00:00Z'

authors:
  - me
  - Victor Alejandro Sanchez
  - Hamish Gordon
  - Mikael Kuusela

tags: []

# Is this a featured talk? (true/false)
featured: false

image:
  caption: 'Image credit: [**Cornell**](https://events.ces.scl.cornell.edu/event/spa2026/summary)'
  focal_point: Right

links:
  - name: Conference Website
    url: https://events.ces.scl.cornell.edu/event/spa2026/summary

# Markdown Slides (optional).
#   Associate this talk with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides = "example-slides"` references `content/slides/example-slides.md`.
#   Otherwise, set `slides = ""`.
slides: ""

# Projects (optional).
#   Associate this post with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `projects = ["internal-project"]` references `content/project/deep-learning/index.md`.
#   Otherwise, set `projects = []`.
projects: ['tmg-hmc']
  # - tmg-hmc
---

<!-- > [!NOTE]
> Click on the **Slides** button above to view the built-in slides feature.

Slides can be added in a few ways:

- **Create** slides using Hugo Blox Builder's [_Slides_](https://docs.hugoblox.com/reference/content-types/) feature and link using the `slides` parameter in the front matter of the talk file
- **Upload** an existing slide deck to this page bundle and link it using `links: [{ type: slides, url: path/to/file } ]` in front matter
- **Embed** your slides (e.g. Google Slides) or presentation video on this page using [shortcodes](https://docs.hugoblox.com/reference/markdown/).

Further event details, including [page elements](https://docs.hugoblox.com/reference/markdown/) such as image galleries, can be added to the body of this page. -->

<iframe src="Bensen_SPA26.pdf#view=Fit&page=1" width="100%" height="600px">
  <p>Your browser does not support embedded PDFs. 
     <a href="Bensen_SPA26.pdf">Download the slides</a>.</p>
</iframe>