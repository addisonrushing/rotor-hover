# Setup

You will need a Linux system running.  This can be accomplished with direct install, Docker, or WSL if using windows.

## Debian Linux using WSL

Use the WSL ([Windows Subsystem for Linux](https://learn.microsoft.com/en-us/windows/wsl/install)) inside windows 11.

Read the microsoft instructions to intall `wsl`.

1. Open the windows `cmd` terminal
2. Update WSL: `wsl --update`
3. Install Debian: `wsl --install -d Debian`
   * For the "linux user" If you use the same name as your Windows User, it will share your home directory.


## Install tools

Install system dependencies required for FLOWUnsteady
- CMake, GCC: For compiling ExaFMM and other native dependencies
- OpenMPI, MPICH: For parallel computing support
- Python 3.11: AirfoilPrep uses the python `imp` module, which is removed in Python 3.12+
- Python packages: numpy, matplotlib, scipy, mpmath for visualization and scientific computing


```shell
sudo apt update
sudo apt install --no-install-recommends pyenv git \
        cmake g++ libopenmpi-dev mpich \
        paraview

## python 3.11
pyenv 3.11
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.bashrc
echo '[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(pyenv init - bash)"' >> ~/.bashrc
. ~/.bashrc

pyenv global 3.11
pip install numpy matplotlib mpmath scipy


## Julia
curl -fsSL https://install.julialang.org | sh
. ~/.bashrc

```

### Install Julia Libraries

```shell
pyenv global 3.11
julia --project=. -e 'using Pkg; Pkg.resolve(); Pkg.instantiate()'
```

### Add PSU_WOPWOP

Obtain a copy of wopwop, and place it in the `PSU_WOPWOP` directory.
