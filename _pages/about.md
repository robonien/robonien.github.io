---
layout: about
title: about
permalink: /
subtitle: M.Sc. student in Robotics at <a href='https://www.tudelft.nl/'>Delft University of Technology</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>M.Sc. Robotics</p>
    <p>Delft University of Technology</p>
    <p>Delft, the Netherlands</p>

selected_papers: false # set to true once you have papers in _bibliography/papers.bib marked with selected={true}
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items from the _news folder
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false # no blog on this site
---

<!-- TODO: This bio is a first draft generated from your CV. Rewrite it in your own voice. -->

Hi! I'm Nien-Cheng (Sam) Wu, an M.Sc. student in Robotics at Delft University of Technology (TU Delft).

I work with Sihao Sun at the AMR Lab <!-- TODO: link the lab name to its website, e.g. [AMR Lab](https://...) --> on **world models for aerial manipulation**, where a JEPA world model plans end-effector trajectories from wrist-camera images and a whole-body controller tracks them. Remotely, I'm working with Morris Chen (CSL @ Taipei Tech) and Juan Alvarez-Padilla (REx Lab @ MIT) on **diffusion-policy planning and RL whole-body control** for a wheeled bipedal robot with a 6-DoF arm.

Before TU Delft, I earned my B.S. in Power Mechanical Engineering at National Tsing Hua University (NTHU), Taiwan, and graduated with the **Dr. I-Chi Mei Memorial Medal**. At NTHU I built a ROS-based robot arm that solves the Tower of Hanoi from voice commands, designed interface circuits for piezoelectric MEMS gyroscopes, and interned as a mechanical engineer at Logitech.

**Research interests:** robot learning, world models, hierarchical planning and whole-body control, aerial and mobile manipulation.

Outside the lab, I captained NTHU's ICT Education volunteer teams in Kenya and Eswatini ([volunteering]({{ '/volunteering/' | relative_url }})), and I play tennis for my university team ([awards]({{ '/awards/' | relative_url }})).

<style>
  /* Top-left of the navbar on this page: keep only the LinkedIn and GitHub icons
     (the bottom of the page still shows every link in _data/socials.yml). */
  .navbar-brand.social a:not([href*="linkedin.com"]):not([href*="github.com"]) {
    display: none;
  }
</style>
