---
layout: post
title: "Automatic Shuttlecock Classification & Arrangement Sweeper"
---

### Overview
A mechanical sweeper designed to automatically collect, evaluate, and arrange badminton shuttlecocks using a wheel-driven conveyor system and optical sensors. Built as a team project in KAIST's ME340 Engineering Design course.

<div class="fig-row">
  <video controls playsinline preload="metadata" class="fig-video is-portrait">
    <source src="{{ '/assets/videos/shuttlecock-sweeper/sweep-test-1.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support the video tag.
  </video>
  <video controls playsinline preload="metadata" class="fig-video is-square">
    <source src="{{ '/assets/videos/shuttlecock-sweeper/sweep-test-2.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>
<p class="fig-caption">
  <span class="fig-label">Prototype tests</span>
  First: pushing the sweeper over a shuttlecock. Second: the sorting module checking a shuttlecock's feathers.
</p>

---

### Key Highlights

#### 1. Problem
Manually collecting and sorting damaged shuttlecocks after badminton practice is inefficient, time-consuming, and physically demanding.

#### 2. Mechanical Design
{: data-nav="Design"}
One ground wheel drives a paddle and a pair of cleated belts, so sweeping and lifting need no motor. The paddle is a wooden board layered with EVA foam: stiff enough to sweep a shuttlecock up, soft enough not to damage it. Two blades worked better than four, which threw shuttlecocks too far back. A shuttlecock travels from floor to top over about 3.5 m of pushing.

<div class="post-fig">
  <img src="{{ '/assets/images/projects/shuttlecock-sweeper/cad-assembly.png' | relative_url }}" alt="CAD Assembly" class="fig-img w-40">
  <p class="fig-caption">
    <span class="fig-label">Fig. 1: CAD Assembly</span>
    CAD assembly of the sweeping mechanism.
  </p>
</div>

#### 3. Smart Classification
{: data-nav="Sorting"}
Developed an Arduino-controlled sorting module utilizing 16 IR light sensors to evaluate the structural integrity of shuttlecock feathers, automatically separating damaged units from reusable ones. It uses the average reading to spot damage and the standard deviation across the sensors to tell broken feathers from light wear.

<div class="post-fig">
  <img src="{{ '/assets/images/projects/shuttlecock-sweeper/feather-light-transmission.jpg' | relative_url }}" alt="Data Visualization" class="fig-img">
  <p class="fig-caption">
    <span class="fig-label">Fig. 2: Feather Integrity Evaluation</span>
    Data visualization of light transmission used to evaluate feather integrity.
  </p>
</div>

#### 4. Tech Stack & Fabrication
{: data-nav="Build"}
* SolidWorks (CAD & Mechanism Design)
* Arduino / C++ (Sensor integration & Motor control)
* 3D Printing & Aluminum Profile Assembly

<div class="fig-row fig-tiles">
  <img src="{{ '/assets/images/projects/shuttlecock-sweeper/prototype-left.jpg' | relative_url }}" alt="Prototype Left" class="fig-img">
  <img src="{{ '/assets/images/projects/shuttlecock-sweeper/prototype-back.jpg' | relative_url }}" alt="Prototype Back" class="fig-img">
  <img src="{{ '/assets/images/projects/shuttlecock-sweeper/prototype-top.jpg' | relative_url }}" alt="Prototype Top" class="fig-img">
</div>
<p class="fig-caption">
  <span class="fig-label">Fig. 3: Assembled Prototype</span>
  The 3D-printed and fully assembled prototype from various angles.
</p>

#### 5. Validation & Limitations
{: data-nav="Testing"}
We surveyed 57 people, mostly students and office workers, plus one badminton coach/player.

* **Against an alternative lifting concept:** the prototype's paddle and belt scored 48.1 importance-weighted points, against 11.9 for a motor-driven design with brooms on the belt.
* **Against existing products:** the prototype is listed at about ₩200,000, compared with ₩3,680,000 for a robotic collector and ₩140,000 for a manual sweeper. It is the only one of the three that sorts out damaged shuttlecocks.

These are ratings from people who saw specifications and a test video, not measured field performance.

**Limitations.** Sorting accuracy was not quantified, and the prototype still misclassified some usable shuttlecocks. It also struggled when many shuttlecocks lay on the floor, and sorting them one at a time was slow. Better optical sensors, a more detailed classifier, and additional lifting belts are the next steps identified in the report.

---

<div class="post-download">
  <a href="{{ '/assets/docs/shuttlecock-me340-report.pdf' | relative_url }}" target="_blank" class="btn btn-primary">
    Download ME340 Final Report (PDF)
  </a>
</div>
