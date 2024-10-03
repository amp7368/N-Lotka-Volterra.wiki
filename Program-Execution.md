# Program Execution

This is a general overview of how the program runs

## Initialize-DB-Connection

Connect to either SQLite or PostgreSQL

## Load-Parameters

currently hardcoded in `src\config\parameters\small_world\small_world_parameters.py`, but in the future, this will be loaded from JSON using multiple types of parameter classes.

## Start-Threadpool

Start threads equal to the thread_count variable in `./ProgramEnv.json`. While there are simulations left to be run, [Run Simulation](#Run-Simulation) &

## Run-Simulation

Generate several settings objects each specific to a SimulationTrial, and a Graph from each settings object. Convert each graph to a population and coefficient matrices. Next, for each settings & graph, [Run-a-Trial](#Run-a-Trial)

## Run-a-Trial

Actually run the trial simulation, either on the CPU or GPU. Run the simulation for some timesteps with a precise euler step, and average the results into the final array with the final less precise euler step.
Start to [Save-and-Analyze](#Save-and-Analyze) on a different thread. Repeat [Run-Simulation](#Run-Simulation)

## Save-and-Analyze

First, save the trial configuration itself, including: initial populations, growth rate, and survival days, in the DSpeciesRun table. Then save coefficients in the DCoefficients table. Next, analyze the coefficients, growth rates, and initial populations, etc., and save them in the DAnalysisDatapoint table by producing a single number for each factor/column.

## End-ThreadPool

Last thread exits the ThreadPool and triggers the program to exit.

## Print-Summary

Print a short summary of how the program exited or raise an exception
