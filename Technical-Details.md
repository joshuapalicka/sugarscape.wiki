This page serves as a guide to some of the general implementation details of the Sugarscape Simulation project in Python.

### Minimizing Non-Standard Library Imports
One of the project's goals was to keep imports of non-standard libraries to a minimum. As a result, the GUI is implemented using Tkinter, and the only non-standard library used is matplotlib.

### Deterministic Model
The Sugarscape model is always deterministic, as a random seed is seeded into a Python `Random` object at the start of each run. This seed can be randomized in the settings, but the model will still be deterministic.

### Conflicting Rules Exception
Many rules in the Sugarscape Simulation do not work together, and some do not work separately from each other. A `MissingRuleException` or `ConflictingRuleException` will be thrown if there is an issue.

### Randomized Agent Turn Orders
Agent turn orders are randomized at the start of each timestep, and each agent acts one after another. This means that one cannot parallelize a single Sugarscape environment, but it is possible to run multiple environments in parallel.

### Composition of sugarscape.py
sugarscape.py consists of one environment object and one to many agent objects.

### Following the Book as Closely as Possible
This implementation follows the Sugarscape Simulation book as closely as possible.