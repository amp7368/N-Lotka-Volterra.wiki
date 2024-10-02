# Generating Networks Overview

An example of how to generate a network with initial conditions can be found in `src\config\parameters\small_world`.

This parameters config will be used across an entire lifetime of the program. It holds all the information needed to generate settings for generate 1 or more TrialRuns.

# Generating Networks Process

### Create Settings

The first goal should be to create the settings class with settings used to create the set of TrialRuns. There's really no reason right now for or against generating more than 1 TrialRun at a time, and is only there because the project started out with a plan for multiple trials in each set. The `Parameters#generate_networks(self, random: Random)` takes the random parameter for generating random settings in the constraints of the Parameters. Generating settings for each trial is straightforward if fields in the Parameters config are instances of FactorGenerator from `src\config\settings_factor.py`.

### Create Network

Next we use that created settings class to create some sort of food web network. This is done easily enough with the [networkx library](https://networkx.org/documentation/stable/index.html#). Take a look at their [generators](https://networkx.org/documentation/stable/reference/generators.html).

Set the 'population' property on each node/species to set the initial population similar to this: `node['population'] = settings.generate_population(random)`

Likewise, set the 'weight' property on each edge/connection between species to set the coefficients matrix: `edge['weight'] = settings.generate_coefficient(random)`

### Outputs

Now return the \[(graph1, settings1), (graph2, settings2), ...\].

The settings need to be serialized into key-value pairs in DAnalysisDatapoint() using the `settings.as_columns(run: DRun)`. Create list of DAnalysisDatapoint(run, get_column("column_name"), column_float_value) for each configuration value in the Settings class.

### Running

The parameters are loaded in `src\config\load_parameters.py`. Next is just to run the program.
