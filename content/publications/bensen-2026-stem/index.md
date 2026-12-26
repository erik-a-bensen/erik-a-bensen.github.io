---
title: Spatial Transport Error Models for Addressing Structural Biases in Aerosol Climate Simulations

# Authors
# A YAML list of author names
# If you created a profile for a user (e.g. the default `admin` user at `content/authors/admin/`), 
# write the username (folder name) here, and it will be replaced with their full name and linked to their profile.
authors:
- Erik A Bensen
- Victor Alejandro Sanchez
- Hamish Gordon
- Mikael Kuusela

# Author notes (such as 'Equal Contribution')
# A YAML list of notes for each author in the above `authors` list
author_notes: []

date: '2026-12-09'

# Date to publish webpage (NOT necessarily Bibtex publication's date).
publishDate: '2026-12-09T23:53:59.500787Z'

# Publication type.
# A single CSL publication type but formatted as a YAML list (for Hugo requirements).
publication_types:
- article-journal

# Publication name and optional abbreviated publication name.
publication: '*arXiv preprint arXiv:2612.15752*. Submitted to *Annals of Applied Statistics*'
publication_short: ''

hugoblox:
  ids:
    doi: 'https://doi.org/10.48550/arXiv.2612.15752'

abstract: 'Atmospheric aerosols are an important driver of global climate through their effects on radiation transfer and cloud formation. One measure of their contribution is Effective Radiative Forcing, a highly uncertain quantity central to climate projections. One approach to reducing this uncertainty is to constrain the physical parameters governing the radiative effect of aerosols by comparing climate simulator outputs to satellite aerosol observations. However, these simulators are systematically misspecified, which must be accounted for when inferring model parameters. Existing approaches use an additive model discrepancy term, but this does not necessarily capture how we expect many simulators to be misspecified. Misspecification in atmospheric dynamics or meteorology could lead to spatial transport errors, where the simulated structure of a feature is correct overall but displaced in space or distorted in shape. We propose a spatiotemporal framework that models these spatial transport errors as random transport maps defined as the gradient of convex Gaussian processes that preserve the total simulated aerosol content. This results in a challenging inference problem with an intractable likelihood. Nevertheless, we can fit the model by sampling transport maps using Exact Hamiltonian Monte Carlo and using Neural Simulation-based Inference with Telescoping Ratio Estimators. We apply our methodology to the atmosphere-only configuration of the UKESM1 climate model and satellite aerosol observations over Central Africa. Our results show the spatial transport error model (STEM) to be a much better fit than additive-only approaches, and we find that the aerosol parameter constraint regions change significantly depending on the model used. This highlights the importance of more principled approaches for modeling systematic misspecifications for reliable parameter inference in climate models.'

# Summary. An optional shortened abstract.
summary: ''

tags: []

# Display this page in a list of Featured pages?
featured: false

# Links
url_pdf: ''
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

# Custom links (uncomment lines below)
# links:
# - name: Custom Link
#   url: http://example.org

# Publication image
# Add an image named `featured.jpg/png` to your page's folder then add a caption below.
image:
  caption: ''
  focal_point: ''
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `projects: ['internal-project']` links to `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: ['tmg-hmc']
---

<!-- Add the **full text** or **supplementary notes** for the publication here using Markdown formatting. -->
