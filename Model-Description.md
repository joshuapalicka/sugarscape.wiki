Our Sugarscape implementation consists of three main classes: sugarscape.py, agent.py, and environment.py. These classes work together to simulate the behavior of a society of agents who live on a two-dimensional grid of sugar patches.


## Class Descriptions
### sugarscape.py
The sugarscape.py file contains the View class, which is responsible for running the simulation and displaying the grid and results in a GUI. The View class creates an instance of the Environment class and a list of Agent objects. It also contains functions for updating the GUI display, running the simulation, and handling user interactions with the GUI.

### environment.py
The environment.py file contains the Environment class, which is responsible for managing the grid of sugar patches and implementing rules such as sugar growth and each site's resource capacity. The Environment class contains functions for initializing the sugar patches, updating the sugar levels, determining where agents are on the grid, and more. It also contains functions for other rules, such as the "spice" rule where agents must consume a second resource.

### agent.py
The agent.py file contains the Agent class, which represents the individual sugar people in the simulation. Each Agent object has attributes such as sugar level, vision range, and metabolism rate. The Agent class contains functions for moving around the grid by interacting with the Environment object, consuming sugar, and interacting with other agents.


## Model Dynamics
The simulation begins by initializing a two-dimensional grid of sugar patches. Each sugar patch has an initial sugar level. Agents are then randomly placed on the grid, with initial sugar levels and other attributes based on user-defined parameters.

During each time step of the simulation, agents move around the grid and consume sugar based on their current sugar levels and the sugar levels of the patches they occupy. The sugar levels of the patches then increase according to a user-defined growth rate. Agents can also interact with each other, either through trade or conflict, based on their proximity and sugar levels.

Additional rules, such as utilicalc, can be enabled in settings.json to further explore the dynamics of the system. To enable utilicalc, you must disable the moveEat rule, which it replaces, and enable utilicalc, which causes the agents to react differently depending on which other rules are also on. It currently works with pollution, combat, spice, and disease. Other rules, which aren't necessarily directly related to the agent movement decisions, such as trade, can be enabled.