This PR adds the following to OpenAI Gym
* multi_arm_bandit environment
* EpsilonGreedyAgent

To do now
* Add reset functionality EpsilonGreedyAgent

Other
* Naming conventions
* Figure out where to put code
* Plotter, logger to be included?

More complicated
* Ideally, we should have a EpsilonGreedyAgent work in the stateful case. It should maintain an estimate of the values for each action in each state and choose in \epsilon - greedy fashion.

Finally
* Remove this page when everything is done.
