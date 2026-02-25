# cs-370-current-emerging-trends-in-CS

Project Reflection

For this project, I developed a pirate intelligent agent using deep Q-learning to solve a pathfinding problem in a treasure hunt game environment. I was provided with starter code that included the maze environment, reward system, and supporting classes such as the experience replay structure and model-building function. My responsibility was to complete the Q-training algorithm (qtrain()), implementing the core reinforcement learning logic that allowed the pirate agent to learn how to navigate the maze and reach the treasure efficiently.

I implemented the deep Q-learning workflow, including epsilon-greedy exploration, experience replay, target network updates, and neural network-based Q-value approximation. Through repeated training epochs, the agent learned to maximize cumulative reward and consistently find the optimal path to the treasure. This project strengthened my understanding of reinforcement learning concepts such as exploration versus exploitation, reward shaping, convergence, and stability techniques used in deep Q-networks.

Connecting This Project to Computer Science

Computer scientists design, analyze, and implement systems that solve complex real-world problems through computation. This project reflects that broader mission. While the environment was a game-based maze, the underlying principles apply to robotics, logistics optimization, autonomous navigation, and many real-world decision-making systems. Reinforcement learning demonstrates how intelligent systems can adapt to dynamic environments without predefined rules, which is increasingly important in modern AI applications.

As a computer scientist, I approach problems by first understanding constraints and objectives, then selecting appropriate algorithms and tools to model the solution. In this case, I analyzed the problem as a sequential decision-making task and selected deep Q-learning as a scalable approach for approximating optimal policies. I focused on structuring the training loop carefully, ensuring stability through experience replay and target networks, and validating performance through consistent win rates and completion checks.

Ethically, computer scientists have a responsibility to ensure that the systems they build are reliable, efficient, and aligned with intended goals. Reinforcement learning systems, especially those used outside gaming contexts, must be transparent, tested rigorously, and deployed responsibly. When building AI systems, I must consider fairness, resource usage, and the broader impact of automation on users and organizations. This project reinforced the importance of thoughtful algorithm design and responsible AI development.
