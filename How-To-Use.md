# Contents
* [Installation through bioconda](#installation-through-bioconda)
* [Manual Installation](#manual-installation)
* [Typical usage](#typical-usage)
* [Advanced usage](#advanced-usage)

# Installation through bioconda
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

# Manual Installation
First you should install conda and create a conda environment:
```
conda create --name hocort
```

Activate the conda environment:
```
conda activate hocort
```

At this point you may install all the required conda dependencies. You may execute the setup.sh script to do so. It is located at the root of the HoCoRT directory:
```
wget https://raw.githubusercontent.com/ignasrum/hocort/main/setup.sh && chmod +x setup.sh && ./setup.sh
```

Now install HoCoRT using the following command:
```
pip install "git+https://github.com/ignasrum/hocort.git"
```

After installing all the tools and dependencies you may deactivate and reactivate the conda environment for Python to pick up pysam and other dependencies:
```
conda deactivate && conda activate hocort
```

Then run it using the following command:
```
hocort
```

# Typical usage
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

# Advanced usage
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.