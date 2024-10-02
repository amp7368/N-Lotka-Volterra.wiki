# Requirements

-   Conda environment manager to manage dependencies
-   If using the GPU for calculations, this must be a **Nvidia** GPU with CUDA capability
-   If using GPU, install the [CUDA toolkit](https://developer.nvidia.com/cuda-downloads)

# Steps to run

### Create conda environment

In the project root directory run `conda env create` which will use `./environment.yml` to install required dependencies. Then activate the environment using `conda activate \[name\]. (default name is lotka)

### Generate ProgramEnv.json

Run the program using `python src/main.py`. This will fail with an error message, but will populate the `./ProgramEnv.json` with the proper format for the next step.

### Edit ProgramEnv.json

Edit the file at `./ProgramEnv.json`. This environment file specifies different aspects of how the program will run, such as an optional seed, the database connection, and cpu threads to use.

### Edit database connections

Continue to edit the file at `./ProgramEnv.json` to edit the database connection strings.

-   If using a postgres database connection:

    1. Set `$.active_connection` to "postgres"
    2. Set the connection details of `$.connections.postgres` to the login details to access the postgres database

-   If using sqlite database connection:
    1. If desired, set the filepath to change where the database will be written.
    2. set `$.connections.sqlite.user_verified_configuration` = true to confirm that you have reviewed the contents of the `./ProgramEnv.json`.

### Run the Program!

Run the program using the same command as before: `python src/main.py`
