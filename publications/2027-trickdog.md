---
layout: publication_post
title: 'TrickDog: Learning Quadrupedal Skateboarding Tricks via Interaction-Gated Reference Progress'
nav-menu: false
show_tile: false
---

<style>
.clip-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
  margin: 0 0 40px;
}
.clip-grid.single { grid-template-columns: 1fr; }
.clip-grid video {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
  border-radius: 12px;
  display: block;
  background: #000;
}
.clip-head { margin-bottom: 24px; }
.clip-head p { margin: 0; line-height: 1.4; }
.clip-head span { color: #666; }
.clip-row-title {
  font-weight: bold;
  font-size: 20px;
  margin: 0 0 8px;
}
@media (max-width: 768px) {
  .clip-grid { gap: 8px; }
  .clip-head span { font-size: 14px; }
}
</style>

<div class="venue">
    arXiv 2026
</div>

<div class="authors">
	<a href="../people/kyungeon-byeon.html">Kyungeon Byeon</a>
	<a>Jinhwan Huhr</a>
	<a href="../people/yoonsang-lee.html">Yoonsang Lee</a>
</div>

<div class="affiliations"> 
    Hanyang University
</div>

<div class="link-buttons">
  <a href="https://arxiv.org/abs/XXXX.XXXXX" rel="noopener noreferrer" target="_blank" class="button icon">
    <span class="ai ai-arxiv"></span>
    <span>arXiv</span>
  </a>
</div>

<!-- ## Video  -->
<div id="iframe_container"> <div id="iframe">
<iframe width="1079" height="607" src="https://www.youtube.com/embed/kCRKZRsoPCA?rel=0" title="TrickDog: Robot Dog Learns Skateboard Tricks from AI-Generated Videos" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div></div>  
<br/>

## Abstract
We aim to enable a quadrupedal robot to perform skateboarding tricks such as manuals, beyond basic maneuvers such as glide and push. Since tricks require poses and contacts in a prescribed order that is hard to specify through rewards alone, we imitate the pose and contact patterns of reference motions. In standard motion imitation, however, brief contact transitions can be diluted in a weighted sum of rewards, and the reference can advance even when contacts are wrong. We hypothesize that using whether each foot's contact target and the board state match the reference as an additional progress condition reproduces the required contact patterns and board states more accurately, and that this condition can be estimated from proprioception alone for real-world deployment. Our framework (1) obtains references from generated videos of skateboarding dogs, (2) gates reference progress with an interaction gate on contact targets and board state, and (3) estimates this gate on the real robot with GateNet as a continuous gate, with two-step training that fine-tunes the policy to the estimate. In simulation, time-based progress reproduced 21.5% of reference ground contacts, versus 98.7% for ours. On a real Unitree A1, both the continuous gate and two-step training were needed for stable push, and the robot performed glide, push, tail manual, and nose manual without foot contact sensors or external sensing.

<!-- ## Real-Robot Results -->

<!-- ffmpeg -i in.mp4 -an -vf "crop=iw:iw*9/16,hqdn3d=2:2:4:4,scale=960:540,fps=30" -c:v libx264 -preset slow -crf 27 -g 240 -movflags +faststart -pix_fmt yuv420p out.mp4 -->

<!-- <div class="clip-grid clip-head">
  <p><b>AI-generated reference</b><br><span>with estimated dog &amp; board poses</span></p>
  <p><b>Real robot</b><br><span>proprioception only</span></p>
</div>

<p class="clip-row-title">Tail Manual</p>
<div class="clip-grid">
  <video autoplay muted loop playsinline preload="metadata"><source src="../assets/publications/2027-trickdog/tail-manual-ref.mp4" type="video/mp4"></video>
  <video autoplay muted loop playsinline preload="metadata"><source src="../assets/publications/2027-trickdog/tail-manual-robot.mp4" type="video/mp4"></video>
</div>
<p class="clip-row-title">Nose Manual</p>
<div class="clip-grid">
  <video autoplay muted loop playsinline preload="metadata"><source src="../assets/publications/2027-trickdog/nose-manual-ref.mp4" type="video/mp4"></video>
  <video autoplay muted loop playsinline preload="metadata"><source src="../assets/publications/2027-trickdog/nose-manual-robot.mp4" type="video/mp4"></video>
</div>
<p class="clip-row-title">Push</p>
<div class="clip-grid">
  <video autoplay muted loop playsinline preload="metadata"><source src="../assets/publications/2027-trickdog/push-ref.mp4" type="video/mp4"></video>
  <video autoplay muted loop playsinline preload="metadata"><source src="../assets/publications/2027-trickdog/push-robot.mp4" type="video/mp4"></video>
</div>
<p class="clip-row-title">Glide</p>
<div class="clip-grid">
  <video autoplay muted loop playsinline preload="metadata"><source src="../assets/publications/2027-trickdog/glide-ref.mp4" type="video/mp4"></video>
  <video autoplay muted loop playsinline preload="metadata"><source src="../assets/publications/2027-trickdog/glide-robot.mp4" type="video/mp4"></video>
</div>

<p class="clip-row-title">Transitions: Glide &harr; Push</p>
<div class="clip-grid single">
  <video autoplay muted loop playsinline preload="metadata"><source src="../assets/publications/2027-trickdog/transition-robot.mp4" type="video/mp4"></video>
</div> -->

## Method Overview
![overview](../assets/publications/2027-trickdog/overview.webp)
(a) References are obtained from AI-generated videos, with estimated dog and board poses. (b) The reference advances by the product of a pose gate and our interaction gate, which checks each foot's contact target and the board state. (c) The interaction gate is computed from privileged simulation information during initial training, and estimated from proprioception by GateNet as a continuous gate during fine-tuning and on the real robot.

## Paper
arXiv: [page](https://arxiv.org/abs/XXXX.XXXXX), [paper](https://arxiv.org/pdf/XXXX.XXXXX)

## BibTeX
```
@article{byeon2026trickdog,
  title   = {TrickDog: Learning Quadrupedal Skateboarding Tricks via Interaction-Gated Reference Progress},
  author  = {Byeon, Kyungeon and Huhr, Jinhwan and Lee, Yoonsang},
  journal = {arXiv preprint arXiv:XXXX.XXXXX},
  year    = {2026}
}
```