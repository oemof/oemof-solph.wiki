## SolydXK, Debian (stable) - 2017

[Basic Installation](#basic-installation) 
[Install Gurobi solver](#gurobi-solver)
[Matplotlib](#matplotlib)
[Install networkx/pygraphviz to plot graphs](#install-networkxpygraphviz-to-plot-graphs)  

### Basic Installation

On a freshly installed system I had to install the following packages.

```sudo apt-get install python-virtualenv python3-dev pkg-config libfreetype6-dev glpk-utils coinor-cbc python3-tk```

### Gurobi solver

dsfad

### Matplotlib

After I followed the installation instructions for oemof ['Using Virtualenv'](http://oemof.readthedocs.io/en/stable/installation_and_setup.html#using-virtualenv-community-driven), I had to modify the matplotlibrc. Just change the backend-line:

```backend : agg```

to 

```backend : tkagg```

You activate your virtualenv by using the following command:

```source your_env_name/bin/activate```

You can change the matplotlibrc using nano (python version may be different):

```nano your_env_name/lib/python3.4/site-packages/matplotlib/mpl-data/matplotlibrc```

Now the examples should work.

```oemof_examples simple_dispatch```

### Install networkx/pygraphviz to plot graphs

Use your package manager to install the following packages.

```sudo apt-get install graphviz graphviz-dev pkg-config```

Use pip with special options to install networkx and pygraphviz.

```pip install pygraphviz --install-option="--include-path=/usr/include/graphviz" --install-option="--library-path=/usr/lib/graphviz/"```

```pip install networkx```

