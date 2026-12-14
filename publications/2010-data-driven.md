---
layout: publication_post
title: Data-Driven Biped Control
nav-menu: false
show_tile: false
---

<div class="venue">
	SIGGRAPH 2010 / ACM TOG
</div>

<div class="authors">
	<a href="../people/yoonsang-lee.html">Yoonsang Lee</a>
	<a href="http://mrl.snu.ac.kr/~sungeun">Sungeun Kim</a>
	<a href="http://mrl.snu.ac.kr/~jehee/">Jehee Lee</a>
</div>

<div class="affiliations"> 
    Seoul National University
</div>

<div class="link-buttons">
  <a href="https://dl.acm.org/doi/10.1145/1778765.1781155" rel="noopener noreferrer" target="_blank" class="button icon">
    <span class="ai ai-doi"></span>
    <span>Publisher</span>
  </a>

  <a href="https://gitcgr.hanyang.ac.kr/publications/2010-data-driven/DataDrivenBipedControl_2010.pdf" rel="noopener noreferrer" target="_blank" class="button icon">
    <span class="fa fa-file-text-o"></span>
    <span>Preprint</span>
  </a>

  <a href="https://gitcgr.hanyang.ac.kr/publications/2010-data-driven/ddbc-slides.pdf" rel="noopener noreferrer" target="_blank" class="button icon">
    <span class="fa fa-file-pdf-o"></span>
    <span>Slides (PDF)</span>
  </a>

  <a href="https://gitcgr.hanyang.ac.kr/publications/2010-data-driven/ddbc-slides-with-video.zip" rel="noopener noreferrer" target="_blank" class="button icon">
    <span class="fa fa-file-powerpoint-o"></span>
    <span>Slides (PPTX)</span>
  </a>
</div>

<!--[Yoonsang Lee](../people/yoonsang-lee.html), [Sungeun Kim](http://mrl.snu.ac.kr/~sungeun), [Jehee Lee](http://mrl.snu.ac.kr/~jehee/)  -->
<!--ACM Transactions on Graphics, Volume 29, Issue 4, Article No.: 129, July 2010 (Proc. SIGGRAPH 2010)-->

![teaser](../assets/publications/2010-data-driven/teaser_web.png)  
*Our data-driven controller allows the physically-simulated biped character to reproduce challenging motor skills captured in motion data.*

## Video 
<div id="iframe_container"> <div id="iframe">
<iframe width="1017" height="765" src="https://www.youtube.com/embed/hpeqxc_1vwo?rel=0" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div></div>  
Full video: [mov](https://gitcgr.hanyang.ac.kr/publications/2010-data-driven/DataDrivenBipedControl_2010.mov) (60.2MB)

Spinning example: 
- original speed - [mov](https://gitcgr.hanyang.ac.kr/publications/2010-data-driven/spin_1x.mov) (1.2MB)
- 1/2 speed - [mov](https://gitcgr.hanyang.ac.kr/publications/2010-data-driven/spin_0.5x.mov) (2.5MB)
- 1/3 speed - [mov](https://gitcgr.hanyang.ac.kr/publications/2010-data-driven/spin_0.33x.mov) (3.8MB)
- 1/4 speed - [mov](https://gitcgr.hanyang.ac.kr/publications/2010-data-driven/spin_0.25x.mov) (4.7MB)

## Abstract
We present a dynamic controller to physically simulate under-actuated three-dimensional full-body biped locomotion. Our data-driven controller takes motion capture reference data to reproduce realistic human locomotion through realtime physically based simulation. The key idea is modulating the reference trajectory continuously and seamlessly such that even a simple dynamic tracking controller can follow the reference trajectory while maintaining its balance. In our framework, biped control can be facilitated by a large array of existing data-driven animation techniques because our controller can take a stream of reference data generated on-the-fly at runtime. We demonstrate the effectiveness of our approach through examples that allow bipeds to turn, spin, and walk while steering its direction interactively.

## Paper
Publisher: [page](https://dl.acm.org/doi/10.1145/1778765.1781155), [paper](https://dl.acm.org/doi/pdf/10.1145/1778765.1781155)\
Preprint: [paper](https://gitcgr.hanyang.ac.kr/publications/2010-data-driven/DataDrivenBipedControl_2010.pdf)

## Presentation
SIGGRAPH 2010 presentation slides: [pdf](https://gitcgr.hanyang.ac.kr/publications/2010-data-driven/ddbc-slides.pdf) (0.7MB), [pptx](https://gitcgr.hanyang.ac.kr/publications/2010-data-driven/ddbc-slides-with-video.zip) (132.7MB)

## Data
Reference motion capture data : [zip](https://gitcgr.hanyang.ac.kr/publications/2010-data-driven/DataDrivenBipedControl_2010_motion.zip) (0.7MB)