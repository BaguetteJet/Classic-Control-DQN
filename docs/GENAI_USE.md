**Prompt:** What is a SupportsFloat?   
**Response:** SupportsFloat is a Python typing protocol that represents any object that can be converted into a float.   
**Usage:** Used for reward to convert to a float when adding total_reward.   

**Prompt:** Why is memory randomly sampled?   
**Response:** If you trained exclusively on the most recent transitions, your training samples would be highly correlated.   
**Usage:** Used to understand code taken from Pytorch.   

**Prompt:** How to get running avg in pandas and numpy?   
**Response:**
```python
avg = np.mean(episode_rewards[-AVG_WINDOW:])
avg = pd.Series(episode_rewards).rolling(window=AVG_WINDOW, min_periods=1).mean()
```
**Usage:** Used both plotting and tracking progress.

**Prompt:** Can you suggest optimisation improvements for this training loop?   
**Response:** Suggested to update parameters directly instead of repeatedly loading state_dict() and update weights every few steps instead of every single step.   
**Usage:** Used both suggestions.

**Prompt:** Create display tables for the following results format, bold min/max values when displaying.   
**Response:** Simple functions to display result tables.   
**Usage:** Used directly, slightly modified.   

**Prompt:** Review results methodology, suggest improvements.   
**Response:** Suggested to save results per run instead of aggregates. Pointed out that overall results should represent the divergence between seeded runs rather than all runs combined.   
**Usage:** Agreed with suggesting, verified and correct flaw.   

**Prompt:** How to save a gif of the trained model.
**Response:** Simple example using PIL.
**Usage:** Modified and implemented.

**Prompt:**  How do I implement Boltzmann exploration based on this source in python  https://towardsdatascience.com/seven-exploration-strategies-in-reinforcement-learning-you-should-know-8eca7dec503b/
**Response:** Gave me python formula for its implementation and explained how it uses temperature
**Usage:** Combined with the existing search classes for its implementation

**Prompt:** How do I implement PER based on this source, https://jaromiru.com/2016/11/07/lets-make-a-dqn-double-learning-and-prioritized-experience-replay/, explain how it works, and why does it sample already added transition is that not temporal correlation?
**Response:** Gave me the basic python class needed to calculate PER and explained the questions I asked.
**Usage:** Used for documenting and implementing PER in the final notebook