The parameters available in the settings.json file are crucial in determining the behavior and appearance of the simulation. All parameters are listed below:

## Rules
* grow: enable/disable sugar growth
* seasons: enable/disable seasonal variation
* moveEat: enable/disable agents moving and eating sugar
* canStarve: enable/disable agents starving to death if they don't have enough sugar
* pollution: enable/disable pollution
* tags: enable/disable cultural tagging
* combat: enable/disable combat
* limitedLifespan: enable/disable limited lifespan for agents
* replacement: enable/disable replacement of dead agents
* procreate: enable/disable agent procreation
* transmit: enable/disable transmission of tags between agents
* spice: enable/disable spice growth
* trade: enable/disable trading between agents
* foresight: enable/disable agents looking ahead to determine if they need sugar or spice later
* credit: enable/disable agents loaning sugar and spice to others
* inheritance: enable/disable wealth passing to an agent's children after they die
* disease: enable/disable disease
* utilicalc: enable/disable utilitarian calculus decision-making

## Rule Parameters
* seasons:
  *  period: integer value representing the number of timesteps in a season
  *  regions: dictionary containing north and south regions with their start and end coordinates
* tags:
  *  tags_length: integer value representing the length of tags
  *  tags0: integer value representing the initial tag value for tribe 0
* combat:
  *  alpha: integer value. When an agent kills another agent, they gain the wealth of the square plus the min of (dead agent's wealth, alpha)
* loans:
  *  rate: float value representing the loan interest rate
  *  duration: integer value representing the loan duration in timesteps
* disease:
  *  immune_system_size: integer value representing the length of the immune system of agents
  *  disease_length: integer value representing the length of each disease
  *  num_diseases: integer value representing the total number of diseases in the environment
  *  num_starting_diseases: integer value representing the number of initial diseases each agent starts with
* pollution:
  *  A: float value representing pollution parameter A (modifier for pollution created from sugar production)
  *  B: float value representing pollution parameter B (modifier for pollution created from sugar consumption)
  *  diffusion_rate: integer value representing the pollution diffusion rate
  *  pollution_start_time: integer value representing the time at which pollution starts
  *  diffusion_start_time: integer value representing the time at which pollution diffusion starts
* foresight:
  *  range_start: integer value representing the starting range of foresight
  *  range_end: integer value representing the ending range of foresight
* utilicalc:
  *  self_interest_scale: unit interval float or null value which determines how much each agent will prefer the decision that benefits them the most, over the decision that benefits the rest of society the most. When null, everyone's utility is considered equally for decision making. When not null, others' utilities are weighted at (multiplied by) (1-self_interest_scale), while the acting agent's decisions are weighted at (self_interest_scale) when determining the best move

## View
* start_paused: enable/disable pausing the simulation at the start
* screen_size: dictionary containing x and y integer values representing the screen size
* grid_size: dictionary containing x and y integer values representing the size of the environment grid
* env_color_hashes: dictionary containing color codes for sugar, spice, both (squares with both sugar and spice), red agents, pink agents, blue agents, and pollution
* graph_update_frequency: integer value representing the frequency of graph updates in timesteps
* bound_graph_data: enable/disable graph data bounding
* bound_to_n_deviations: integer value representing the number of standard deviations to bound graph data
* location_canvas_grid_size: integer value representing the size of the location canvas grid
* create_log_on_exit: enable/disable log creation on simulation exit

## Env
* is_random: a boolean indicating whether simulation is seeded with a randomly-generated number, if false, random_seed is used
* random_seed: an integer specifying the seed for the random number generator used for all random decisions
* total_agents: a dictionary containing the initial number of agents for each type
* agent_distributions: an object describing the range of positions for each type of agent's initial spawns on start of simulation
* max_capacity: an integer specifying the maximum amount of sugar that a site can hold
* sites: an object describing the locations of the special sites on the environment
* growth_factor: a dictionary containing parameters for sugar (and spice if enabled) growth in the environment

## Agents
* max_agent_metabolism: An integer value representing the maximum metabolism an agent can have.
* max_agent_vision: An integer value representing the maximum vision an agent can have.
* initial_endowments: A dictionary with keys "min" and "max" representing the minimum and maximum initial endowments for each initial agent.
* death_age_range: A dictionary with keys "min" and "max" representing the minimum and maximum age an agent can live up to.
* fertility_age_ranges: A dictionary with keys "male" and "female", each having a dictionary with keys "min_start", "max_start", "min_end", and "max_end". These represent the age ranges in which male and female agents can begin and end reproducing.


