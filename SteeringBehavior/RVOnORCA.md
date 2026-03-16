# Reciprocal Velocity Obstacles & Optimal Reciprocal Collision Avoidance

## Velocity Obstacles
Features:
1. Decentralized: each robot makes its own decisions rather than all robots being slaved to a central controller
2. Independent: making decisions base **solely** on each **robot's observation of other robot's position and velocities**

meaning:
* VO agents do NOT explicitly communicate or coordinate with each other
* Focus on the behavior of **individual** agents
* Could go wrong due to the lack of coordination, makes mistakes when predicting what other agents are going to do

## Introducing RVO
Assumptions:
* Other agents are also using RVO
  - Each agent would move **only halfway out** of the way of the collision, *anticipating* that the other agent would do its part as well by moving halfway in the other direction

### Examining RVO's Guarantees



