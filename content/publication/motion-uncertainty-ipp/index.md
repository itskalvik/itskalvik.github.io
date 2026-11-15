---
title: "Robot-Motion-Uncertainty-Aware Informative Path Planning with Guaranteed Estimation Uncertainty"

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - admin
  - Saurav Agarwal
  - Srinivas Akella
  - Jason O'Kane

date: '2026-10-26T00:00:00Z'
doi: ''

# Schedule page publish date (NOT publication's date).
publishDate: '2026-10-26T00:00:00Z'
hide_date: true
reading_time: false

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ['preprint']

# Publication name and optional abbreviated publication name.
publication: $ $ *Under Review*
publication_short: $ $ *Under Review*

abstract: Environmental monitoring robots often need to estimate data fields (e.g., salinity, temperature, bathymetry) under tight resource constraints and operational uncertainty from localization error, actuation noise, and disturbances. Classical lawnmower surveys provide geometric coverage guarantees but can oversample predictable regions. Informative path planning (IPP) leverages spatial correlations to reduce such redundancy, but typically offers no estimation-quality guarantees, especially when robot motion is stochastic. This paper addresses motion-uncertainty-aware IPP with guaranteed estimation uncertainty in complex environments$:$ computing a shortest path whose measurements ensure that the Gaussian process (GP) posterior variance---an intrinsic uncertainty measure that lower-bounds the mean-squared prediction error \ka{under the GP model}---remains below a user-specified threshold over the monitoring region, even under execution noise. <p><br></p> We propose a three-stage approach$:$ (i) learning a GP model from prior information; (ii) transforming the GP kernel into binary coverage maps that identify where uncertainty can be reduced below the target threshold while accounting for deviations between planned and realized sensing locations; and (iii) planning a near-shortest route satisfying the global uncertainty constraint. Our approach supports non-stationary kernels for spatially varying correlations and non-convex environments with obstacles. We provide near-optimal approximation guarantees for selecting sensing locations and for the joint selection-and-routing problem, including guarantees that remain valid under stochastic robot motion. Experiments on real-world topographic data show that our planners meet uncertainty targets with fewer sensing locations and shorter travel distances than representative baselines. Field experiments with autonomous surface and underwater vehicles validate the practical feasibility of the approach.<p><br></p>{{< rawhtml >}}<p align="center"><div class="video-con"><iframe width="560" height="315" src="https://www.youtube.com/embed/OF0XIoC99RQ?si=d0VuX5WdtWPwQ318" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></div></p>{{< /rawhtml >}}<p><br></p>{{< rawhtml >}}<p align="center"><div class="video-con"><iframe width="560" height="315" src="https://www.youtube.com/embed/w2nqeO2Ayro?si=eR2HibtLFD1hV4xg" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></div></p>{{< /rawhtml >}}<p><br></p>{{< rawhtml >}}<p align="center"><div class="video-con"><iframe width="560" height="315" src="https://www.youtube.com/embed/ZBJ_pd1cSD8?si=6FUf77fqFQemz387" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe></div></p>{{< /rawhtml >}}

tags: []

# Display this page in the Featured widget?
featured: false

links:
url_pdf:
url_video: 
url_code: 
---