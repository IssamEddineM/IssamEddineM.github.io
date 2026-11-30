Image structure
- portfolio/images/project-01.jpg ... project-12.jpg : cover images, used by the Portfolio list (1600 x 1000, 8:5).
- portfolio/<project-slug>/images/ : extra images of that project only, used by its own page.
    name.jpg       thumbnail shown on the page (1600 x 1000, white margins, nothing cropped)
    name-full.jpg  full-size version opened on click (max 2400 px wide)
Each project page also reuses its cover with ../images/project-NN.jpg.
