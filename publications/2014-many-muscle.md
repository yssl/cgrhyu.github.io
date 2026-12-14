---
layout: publication_post
title: Locomotion Control for Many-Muscle Humanoids
nav-menu: false
show_tile: false
---

<div class="venue">
	SIGGRAPH Asia 2014 / ACM TOG
</div>

<div class="authors">
	<a href="../people/yoonsang-lee.html">Yoonsang Lee<sup>1,2</sup></a>
	<a href="https://www.snubh.org/common/layer/drIntroduce.do?sDpCd=OS&sDpCdDtl=OS&sDrSid=1001025&sDrStfNo=65407&sDpTp=">Moon Seok Park<sup>3</sup></a>
	<a href="http://calab.hanyang.ac.kr/cgi-bin/home.cgi?node=Taesoo">Taesoo Kwon<sup>4</sup></a>
	<a href="http://mrl.snu.ac.kr/~jehee/">Jehee Lee<sup>1</sup></a>
</div>

<div class="affiliations"> 
    <div><sup>1</sup> Seoul National University</div>
    <div><sup>2</sup> Samsung Electronics Co., Ltd.</div>
    <div><sup>3</sup> Seoul National University Bundang Hospital</div>
    <div><sup>4</sup> Hanyang University</div>
</div>

<div class="link-buttons">
  <a href="https://dl.acm.org/doi/10.1145/2661229.2661233" rel="noopener noreferrer" target="_blank" class="button icon">
    <span class="ai ai-doi"></span>
    <span>Publisher</span>
  </a>

  <a href="https://gitcgr.hanyang.ac.kr/publications/2014-many-muscle/many-muscle.pdf" rel="noopener noreferrer" target="_blank" class="button icon">
    <span class="fa fa-file-text-o"></span>
    <span>Preprint</span>
  </a>

  <a href="https://gitcgr.hanyang.ac.kr/publications/2014-many-muscle/many-muscle-slides.pdf" rel="noopener noreferrer" target="_blank" class="button icon">
    <span class="fa fa-file-pdf-o"></span>
    <span>Slides (PDF)</span>
  </a>

  <a href="https://gitcgr.hanyang.ac.kr/publications/2014-many-muscle/many-muscle-slides.pptx" rel="noopener noreferrer" target="_blank" class="button icon">
    <span class="fa fa-file-powerpoint-o"></span>
    <span>Slides (PPTX)</span>
  </a>
</div>

<!--[Yoonsang Lee](../people/yoonsang-lee.html), [Moon Seok Park](https://www.snubh.org/common/layer/drIntroduce.do?sDpCd=OS&sDpCdDtl=OS&sDrSid=1001025&sDrStfNo=65407&sDpTp=), [Taesoo Kwon](http://calab.hanyang.ac.kr/cgi-bin/home.cgi?node=Taesoo), [Jehee Lee](http://mrl.snu.ac.kr/~jehee/)  -->
<!--ACM Transactions on Graphics, Volume 33, Issue 6, Article No.: 218, November 2014 (Proc. SIGGRAPH Asia 2014)-->

![teaser](../assets/publications/2014-many-muscle/many-muscle.png)

## Video 
<div id="iframe_container"> <div id="iframe">
<iframe width="1280" height="720" src="https://www.youtube.com/embed/O0zxRbZ_kNM?rel=0" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div></div>  
[Download mp4 (52.7MB)](https://gitcgr.hanyang.ac.kr/publications/2014-many-muscle/many-muscle.mp4)

## Abstract
We present a biped locomotion controller for humanoid models actuated by more than a hundred Hill-type muscles. The key component of the controller is our novel algorithm that can cope with step-based biped locomotion balancing and the coordination of many nonlinear Hill-type muscles simultaneously. Minimum effort muscle activations are calculated based on muscle contraction dynamics and online quadratic programming. Our controller can faithfully reproduce a variety of realistic biped gaits (e.g., normal walk, quick steps, and fast run) and adapt the gaits to varying conditions (e.g., muscle weakness, tightness, joint dislocation, and external pushes) and goals (e.g., pain reduction and efficiency maximization). We demonstrate the robustness and versatility of our controller with examples that can only be achieved using highly-detailed musculoskeletal models with many muscles.

## Paper
Publisher: [page](https://dl.acm.org/doi/10.1145/2661229.2661233), [paper](https://dl.acm.org/doi/pdf/10.1145/2661229.2661233)\
Preprint: [paper](https://gitcgr.hanyang.ac.kr/publications/2014-many-muscle/many-muscle.pdf), [supp doc](https://gitcgr.hanyang.ac.kr/publications/2014-many-muscle/many-muscle_supp.pdf)

## Presentation
SIGGRAPH Asia 2014 presentation slides: [pdf](https://gitcgr.hanyang.ac.kr/publications/2014-many-muscle/many-muscle-slides.pdf) (2.1MB), [pptx](https://gitcgr.hanyang.ac.kr/publications/2014-many-muscle/many-muscle-slides.pptx) (96.8MB)

## Data
Humanoid models & Reference motions: [zip](https://gitcgr.hanyang.ac.kr/publications/2014-many-muscle/many-muscle_data.zip) (7.8MB)