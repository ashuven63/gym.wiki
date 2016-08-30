This PR adds the following to OpenAI Gym
* multi_arm_bandit environment
* EpsilonGreedyAgent

To do now
1. Add reset functionality EpsilonGreedyAgent

Other
1. Naming conventions
2. Figure out where to put code
3. Plotter, logger to be included?

More complicated
1. Ideally, we should have a EpsilonGreedyAgent work in the stateful case. It should maintain an estimate of the values for each action in each state and choose in \epsilon - greedy fashion.

Finally
* Remove this page when everything is done.
