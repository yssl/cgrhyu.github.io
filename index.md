---
layout: home
title: Home

landing-title: 'Computer Graphics & Robotics Lab.'
#landing-title: 'CGR Lab'

#description: 'Our research group aims to understand various aspects (movements, structure designs, underlying mechanisms, etc.) of natural or artificial creatures (humans, animals,  robots, etc.) and realize them in from virtual environment to real world.'
description: null

image: null
author: null
show_tile: false

#video_poster: /assets/video/hero-poster.jpg

# Extract mp4 for background
# <duration>: seconds. 5~6s would be proper.

# ffmpeg -ss <start time HH:MM:SS.xx> -i <input.mp4> -t <duration> -an -vf "scale=1080:-2,fps=30" -c:v libx264 -preset veryfast -crf 25 -movflags +faststart -pix_fmt yuv420p <output.mp4>

# ffmpeg -i tail_manual_real.mp4 -an -vf "crop=iw:iw*9/16,hqdn3d=4:4:8:8,scale=960:-2,fps=24" -c:v libx264 -preset slow -crf 30 -movflags +faststart -pix_fmt yuv420p 2027-trickdog-bg-v4.mp4

video_playlist:
  - /assets/video/2027-trickdog-bg-v4.mp4
  - /assets/video/2026-nmp-bg.mp4
  - /assets/video/2026-learning-surfing-like-bg-v2.mp4
  - /assets/video/2025-freemusco-bg.mp4
  - /assets/video/2025-physicsfc-bg.mp4
  - /assets/video/2025-touchwalker-bg-v2.mp4
  - /assets/video/2025-b2f-bg.mp4
---

Our research group aims to understand various aspects (movements, structure designs, underlying mechanisms, etc.) of natural or artificial creatures (humans, animals,  robots, etc.) and realize them in from virtual environment to real world.

Our research interests include:

* Deep control policies for virtual characters / physical robots
* Deep motion synthesis
* Simulating human body / movement mechanisms
* Other cutting-edge computer graphics / robotics technologies


아래와 같이 생각하는 열정적인 학생들을 환영합니다!

* 게임 속 캐릭터 모션을 더 멋지고 사실적으로 만들고 싶다.
* 딥러닝 및 심층강화학습을 통해 캐릭터 애니메이션을 만들고 싶다.
* 물리 시뮬레이션으로 캐릭터를 자연스럽게 움직이게 하고 싶다.
* 인체의 근육을 모델링하여 스포츠 동작을 시뮬레이션 해보고 싶다.
* 로봇이 다양한 실세계 태스크를 수행하도록 제어해보고 싶다.
<!--* 이 모든 과정을 충실한 단위테스트로 뒷받침되는, 좋은 설계에 기반한 좋은 코드로 구현하고 싶다.-->

**Youtube channel: [https://www.youtube.com/@cgrlab/](https://www.youtube.com/@cgrlab/)**
