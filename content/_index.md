---
# Leave the homepage title empty to use the site title
title: ''
date: 2025-11-26
type: landing

design:
  # Default section spacing
  spacing: '3rem'

sections:
  # Photo, name, role, short bio, interests and links. Read from `content/authors/admin/`.
  - block: home-header
    id: about
    content:
      username: admin
      text: |-
        I work on explainable AI. My research develops methods that explain the predictions of deep neural networks, with an emphasis on explanations that are theoretically grounded and reliable in practice. I have applied explanation methods to vision models and to scientific models such as AlphaFold2, and I am interested in extending them to language and multimodal models.
      button:
        text: Resume
        url: uploads/resume.pdf
    design:
      css_class: hbx-bg-gradient
      spacing:
        padding: ['4.5rem', 0, '3.5rem', 0]

  # Short dated list. Add the newest item at the top.
  - block: home-news
    id: news
    content:
      title: News
      items:
        - date: Dec 2026
          text: '[ERIG](https://braceletboy.github.io/ERIG/) was accepted at **WACV 2027**. The project page, poster and slides are online.'
        - date: Mar 2026
          text: 'Integrated Sensitivity Gradients appeared at an **ICLR 2026** workshop on trustworthy AI.'
        - date: Nov 2025
          text: 'Our paper on explaining protein-folding networks was published at **ICCABS**.'
        - date: Jul 2025
          text: 'Our study of deep-learning models for water-stage prediction was published in the *Journal of Water Resources Planning and Management*.'
        - date: Apr 2025
          text: 'Returned to [ASML](https://www.asml.com/en) for a second summer as a Machine Learning Intern.'
        - date: May 2024
          text: 'Joined [ASML](https://www.asml.com/en) as a Machine Learning Intern, working on failure prediction.'
    design:
      spacing:
        padding: ['3.5rem', 0, '1.75rem', 0]

  # Cards for every publication with `featured: true`.
  - block: home-featured
    id: selected
    content:
      title: Selected Publication
      folder: publications
    design:
      spacing:
        padding: ['1.75rem', 0, '1.75rem', 0]

  - block: collection
    id: publications
    content:
      title: All Publications
      text: ''
      filters:
        folders:
          - publications
        exclude_featured: false
    design:
      view: citation
      spacing:
        padding: ['1.75rem', 0, '1.75rem', 0]

  # Education and experience in brief. Read from `content/authors/admin/`.
  - block: home-background
    id: background
    content:
      title: Background
      username: admin
    design:
      spacing:
        padding: ['1.75rem', 0, '5rem', 0]
---
