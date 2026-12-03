---
layout: post
title: "Development of a Drone Landing Gear Mimicking Feline Skeletal Structure"
# date: 2019-04-01
---

### Overview
A drone landing gear designed to ensure safe landings and prevent cargo damage by mimicking the shock-absorbing skeletal structure of a cat.

---

### Key Highlights

#### 1. Problem
During drone deliveries, packages and their internal contents are at risk of damage upon landing or dropping, necessitating an improved landing gear system for effective shock absorption.

#### 2. Mechanism & Design
Developed a 3D-printed landing gear that replicates the leg proportions of a cat's skeleton. To mitigate impact, neodymium magnets were integrated between the joints to utilize repulsive forces like a spring, and PVC foam was attached to the bottom of the feet. The legs were arranged radially, rather than straight, for enhanced stability and buffering.

<div class="fig-row">
  <div class="fig-col">
    <img src="{{ '/assets/images/projects/landing-gear/straight-leg.jpg' | relative_url }}" alt="Straight Leg Arrangement" class="fig-img fig-cover">
    <p class="fig-caption">
      <span class="fig-label">Fig. 1: Straight (11-shaped) Leg Arrangement Model</span>
      Initial design mimicking a cat's straight leg stance. Neodymium magnets between joints act as shock-absorbing springs.
    </p>
  </div>
  <div class="fig-col">
    <img src="{{ '/assets/images/projects/landing-gear/radial-leg.jpg' | relative_url }}" alt="Radial Leg Arrangement" class="fig-img fig-cover">
    <p class="fig-caption">
      <span class="fig-label">Fig. 2: Radial Leg Arrangement Model</span>
      Legs are attached radially to distribute impact evenly, offering superior shock absorption and landing stability.
    </p>
  </div>
</div>

#### 3. Performance
Drop tests demonstrated that a 1.5kg model could reliably land from a height of 1m. Furthermore, when the drop height was kept under 50cm, the system successfully supported a heavier 3kg model. The radial leg arrangement also proved to have superior buffering performance compared to a straight, 11-shaped arrangement.

#### 4. Validation
Drop experiments were conducted using a PASCO motion (ultrasonic) sensor to continuously measure position, velocity, and acceleration. The results verified that the mechanism successfully generated a damped oscillation, which effectively prolonged the impact time and significantly reduced the overall impact force.

<div class="post-fig">
  <img src="{{ '/assets/images/projects/landing-gear/drop-test-setup.jpg' | relative_url }}" alt="Setup for the Drop Experiment" class="fig-img w-60">
  <p class="fig-caption">
    <span class="fig-label">Fig. 3: Drop Experiment Setup</span>
    A central rod ensures a straight vertical drop, while weights are distributed circularly to prevent structural damage.
  </p>
</div>

---

<div class="post-download">
  <a href="{{ '/assets/docs/landing-gear-paper-ko.pdf' | relative_url }}" target="_blank" class="btn btn-primary">
    Download Full Research Paper (PDF, Korean)
  </a>
</div>

<p class="post-note">
  Note: This research was conducted and originally published under the name Joonseo Kim.
</p>
