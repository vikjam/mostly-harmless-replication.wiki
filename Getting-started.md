This page contains some tips and suggestions for the various languages used in this repository.

# Stata
The simplest way to use Stata is simply to use the app. If you prefer to not use the do-file editor that comes with Stata, your [text editor of choice](http://fmwww.bc.edu/repec/bocode/t/textEditors.html) will probably have some support for Stata syntax and possibly additional features. For example, Sublime Text has a couple of packages, [Sublime Stata Enhanced](https://github.com/andrewheiss/SublimeStataEnhanced) and [Stata Editor](https://github.com/mattiasnordin/StataEditor). See the Sublime Text tips below for details. It is also possible to interact with Stata from the command line by installing the command line tools. You can then invoke Stata with the command, ``stata-se`` (or something similar based on your version of Stata). In order to use Stata from the command like you'll likely need to click "Install Terminal Utility..." in the Stata app once.

# R
You can use the app accompanied with your R installation, but it is generally advisable to use an improved R IDE such as [RStudio](http://www.rstudio.com) or [Microsoft R Open](https://mran.microsoft.com/open/), which are both free to use. R can be invoked from the command line via the command ``R`` (if you use ``R`` from the command line, you should consider installing [radian](https://github.com/randy3k/radian) for a better command line experience). See below for Sublime Text support.

# Python
There are many ways to get started with Python. A simple approach for people interested in using Python for data analysis is to install [Anaconda](http://continuum.io/downloads). For interacting with Python, many find [Jupyter](https://jupyter.org) notebooks to be useful. For individuals coming from Stata, R or Matlab, an IDE like [Spyder](https://jupyter.org) may feel familiar.

You can also install everything via command line tools.

## Installing Python without an IDE
### macOS
You already have Python installed on macOS, but it's best to get the latest version of Python and not mess around with your system Python. One way is to use a Python manager such as [pyenv](https://github.com/yyuu/pyenv), which you can install with [Homebrew](http://brew.sh):
```
brew update
brew install pyenv
```
Make sure to follow the instructions on [pyenv](https://github.com/yyuu/pyenv) for adding shims to your .bash_profile or .bash_rc. It's helpful to use something like the [Scipy Superpack](http://stronginference.com/ScipySuperpack/) to install all the libraries used in Python for data analysis.

# Julia
Julia does not come with much of interface, [JuliaPro](http://juliacomputing.com/products/juliapro.html) and [Juno](http://junolab.org) provide a nice graphical interface. [IJulia](https://github.com/JuliaLang/IJulia.jl) provides another alternative to interacting with Julia. Quantitive Economics has a [nice guide](http://quant-econ.net/jl/getting_started.html#ijulia) to setting up Julia. Also, checkout the [Wikibooks guide](https://en.wikibooks.org/wiki/Introducing_Julia/Getting_started) about getting started with Julia (in particular, the advice on how to invoke Julia from the command line).

## Reading Stata files into Julia
[ReadStat](https://github.com/WizardMac/ReadStat.jl) provides the ability to read Stata files directly into Julia. In order to install it, you'll first need to install some dependencies.
### macOS
With macOS, you can install the necessary dependencies with the following:
```
brew update
brew install ragel libiconv
git clone https://github.com/WizardMac/ReadStat.git
cd ReadStat
make
sudo make install
```
Then you can install DataRead in Julia,
```julia
Pkg.clone("https://github.com/WizardMac/DataRead.jl.git")
```

Alternatively, [StatFiles](https://github.com/davidanthoff/StatFiles.jl) extends [FileIO](https://github.com/JuliaIO/FileIO.jl) to import SAS, SPSS, and Stata files.

# Editing Code

## Jupyter Lab

[Jupyter Lab](https://jupyterlab.readthedocs.io/en/stable/) has become a popular interface for working with Jupyter notebooks.

### Kernels

The impetus for Jupyter notebooks was Python, but you can install additional "kernels" so that you can use with Stata, R or Julia in a Jupyter notebook.

### Useful extensions for Jupyter Lab

- [jupyterlab-toc](https://github.com/jupyterlab/jupyterlab-toc): Get a helpful table of contents in the sidebar for navigating your notebook.
- [jupyterlab-variableInspector](https://github.com/lckr/jupyterlab-variableInspector): A quick way to browse variables you have defined in your notebook.

### Miscellaneous 

- Checkout this [Medium post](https://towardsdatascience.com/getting-the-most-out-of-jupyter-lab-9b3198f88f2d) by Towards Data Science on additional features.