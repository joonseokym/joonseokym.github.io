---
layout: post
title: "Optimization of Deep Reinforcement Learning for Control Problems"
---

### Overview
An intensive algorithmic research project focused on stabilizing and optimizing a Double Deep Q-Network (DDQN) agent to solve the CartPole control problem by systematically tuning hyperparameters. The work was done in KAIST's Pre-URP program, on site at the Gwangju Institute of Science and Technology (GIST) under Professor Jeha Ryu.

---

### Key Highlights

#### 1. Problem
While Deep Reinforcement Learning (DRL) is a powerful tool for robotic control, models like Q-Networks often suffer from training instability and overestimation. Achieving fast, reliable, and consistent convergence requires rigorous tuning of the algorithm's hyperparameters, which is traditionally a highly heuristic and time-consuming process.

#### 2. Methodology & Optimization
Implemented a DDQN algorithm using Keras and the OpenAI Gym CartPole environment. To maximize learning efficiency, an extensive A/B testing framework was constructed to systematically tune 11 distinct variables—including learning rate, epsilon decay, network depth, and activation functions. Each variation was trained for 100 episodes to evaluate its impact on mean scores and standard deviation.

<div class="post-fig">
  <img src="{{ '/assets/images/projects/ddqn-optimization/cartpole.jpg' | relative_url }}" alt="CartPole Simulation Environment" class="fig-img w-50">
  <p class="fig-caption">
    <span class="fig-label">Fig. 1: CartPole Simulation Environment</span>
    The OpenAI Gym CartPole environment where the DDQN agent was trained to balance the pole by applying lateral forces to the cart.
  </p>
</div>

#### 3. Performance
Successfully identified the optimal combination of hyperparameters that maximized reward acquisition. The finely tuned architecture—utilizing 4 hidden layers, 24 nodes, a batch size of 32, the Nadam optimizer, a learning rate of 0.001, and the ReLU activation function—demonstrated highly stable and efficient policy learning compared to the baseline.

#### 4. Validation
Evaluated the optimized DDQN model against the default model over 1,000 episodes, tracking the number of trials required to achieve the success threshold (an average score > 195 over the last 100 episodes). The default model required an average of 549.6 episodes to pass and failed to converge 40% of the time. In contrast, the optimized model achieved the threshold in just 151.8 episodes on average across all trials, representing a ~72% improvement in learning efficiency.

<div class="fig-row">
  <div class="fig-col">
    <img src="{{ '/assets/images/projects/ddqn-optimization/default-learning-curve.jpg' | relative_url }}" alt="Default Model Performance" class="fig-img fig-cover">
    <p class="fig-caption">
      <span class="fig-label">Fig. 2: Default Model Learning Curve</span>
      Graph of 1000 running episodes using the default parameters. Note the instability and failure of two trials to reach the threshold.
    </p>
  </div>
  <div class="fig-col">
    <img src="{{ '/assets/images/projects/ddqn-optimization/optimized-learning-curve.jpg' | relative_url }}" alt="Optimized Model Performance" class="fig-img fig-cover">
    <p class="fig-caption">
      <span class="fig-label">Fig. 3: Optimized Model Learning Curve</span>
      Graph of 1000 running episodes using the tuned hyperparameters. Convergence is much faster, achieving stability in an average of 151.8 episodes.
    </p>
  </div>
</div>

---

<div class="post-download">
  <a href="{{ '/assets/docs/ddqn-preurp-report-ko.pdf' | relative_url }}" target="_blank" class="btn btn-primary">
    Download Full Research Report (PDF, Korean)
  </a>
</div>

<p class="post-note">
  Note: This research was conducted and originally published under the name Joonseo Kim.
</p>
