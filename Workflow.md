# The Tree-of-Life's Workflow

Tree-of-Life is designed to serve Python-based or Python-dependent projects. Once executed, it installs a system independent Python distribution (via Miniconda) and the required Python libraries (dependencies) of the host project. Also, its architecture allows the developer to write the project's executable files that are configured accordingly to the project's dependencies and consequently made available for the user after installation.

Read on how to implement Tree-of-Life in your project [here](https://github.com/joaomcteixeira/Tree-of-Life/wiki/Implementation).

## Installation

The aim of Tree-of-Life is to setup the host project (installation) in the users computer with the minimum effort from the user by providing _single-click_ installation:

```
python tree_of_life.py
```

Tree-of-Life aims to be platform independent. Python itself provides a flawless interface between developers and the different OS platforms, therefore, Tree-of-Life is written fully in Python an is compatible with Python 2.7 and 3.x series. I consider safe to rely on Python because nowadays (year 2018) virtually every computer has Python installed and the above command can be executed straightforwardly; installing Python from scratch in the user's computer lies outside this project.

You are invited to read the `tree_of_life.py` file to understand its workflow from the developer's point of view.

From the user's point of view, the installation workflow is as follows:

1. Queries user if to install the Python-dependencies _automatically_ or _manually_.
    1. If, _automatic_ (recomended):
        1. checks available disk space
        1. checks if previous Miniconda installation exists
        1. Installs the latest version of Miniconda locally in the projects folder and according to the user's platform
        1. installs the project's Python ENV as described in the `yml` file inside the `install` folder
    1. If, _manual_ (proficient Python users):
        1. warns the user that he/she must install the required dependencies manually
        1. Does NOT install any Python package
1. Creates the executable files following the `executables.py` file
    1. _exec_ files are linked to the project's Python dependencies via _shebang_
    1. the _shebang_ is defined in agreement to the previous query:
        1. if the Python ENV was installed, points to that env
        1. if no Python was installed, points to the current Python executable
    1. In _manuall_ installations, _shebangs_ should also be configured by the user
1. Creates the `installation_vars.py` file. This file registers all installation variables that are required for _updating_ purposes.

## Updater
