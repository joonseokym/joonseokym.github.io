---
layout: post
title: "Automatic Shuttlecock Classification & Arrangement Sweeper"
---

### Overview
A mechanical sweeper designed to automatically collect, evaluate, and arrange badminton shuttlecocks using a wheel-driven conveyor system and optical sensors.

---

### Key Highlights

#### 1. Problem
Manually collecting and sorting damaged shuttlecocks after badminton practice is inefficient, time-consuming, and physically demanding.

#### 2. Mechanical Design
Engineered a wheel-powered conveyor belt system with brush-type propellers to sweep and lift shuttlecocks without requiring an external power source for mobility.

<div class="post-fig">
  <img src="{{ '/assets/images/projects/shuttlecock-sweeper/cad-assembly.png' | relative_url }}" alt="CAD Assembly" class="fig-img w-40">
  <p class="fig-caption">
    <span class="fig-label">Fig. 1: CAD Assembly</span>
    CAD assembly of the sweeping mechanism.
  </p>
</div>

#### 3. Smart Classification
Developed an Arduino-controlled sorting module utilizing 16 IR light sensors to evaluate the structural integrity of shuttlecock feathers, automatically separating damaged units from reusable ones.

<div class="post-fig">
  <img src="{{ '/assets/images/projects/shuttlecock-sweeper/feather-light-transmission.jpg' | relative_url }}" alt="Data Visualization" class="fig-img">
  <p class="fig-caption">
    <span class="fig-label">Fig. 2: Feather Integrity Evaluation</span>
    Data visualization of light transmission used to evaluate feather integrity.
  </p>
</div>

#### 4. Tech Stack & Fabrication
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

#### 5. Validation
Conducted extensive A/B testing, focus group interviews, and competitive analysis against existing commercial products, demonstrating superior cost-effectiveness and user convenience.

<div class="fig-row">
  <video controls class="fig-video is-portrait">
    <source src="{{ '/assets/videos/shuttlecock-sweeper/sweep-test-1.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support the video tag.
  </video>
  <video controls class="fig-video is-square">
    <source src="{{ '/assets/videos/shuttlecock-sweeper/sweep-test-2.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support the video tag.
  </video>
</div>
<p class="fig-caption">
  <span class="fig-label">Fig. 4: Performance Validation</span>
  Test videos showing the shuttlecock sweeping and lifting process.
</p>

---

<div class="post-download">
  <a href="{{ '/assets/docs/shuttlecock-me340-report.pdf' | relative_url }}" target="_blank" class="btn btn-primary">
    Download ME340 Final Report (PDF)
  </a>
</div>
