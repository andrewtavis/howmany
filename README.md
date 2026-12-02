<a id="top"></a>

<div align="center">
  <a href="https://codeberg.org/andrewtavis/howmany"><img src="https://codeberg.org/andrewtavis/howmany/raw/branch/main/.forgejo/resources/logo/howmany_logo_transparent.png" width=545 height=150></a>
</div>

<ol></ol>

[![pyversions](https://img.shields.io/pypi/pyversions/howmany.svg?logo=python&logoColor=FFD43B&color=306998)](https://pypi.org/project/howmany/)
[![pypi](https://img.shields.io/pypi/v/howmany.svg?color=4B8BBE)](https://pypi.org/project/howmany/)
[![pypistatus](https://img.shields.io/pypi/status/howmany.svg)](https://pypi.org/project/howmany/)
[![license](https://img.shields.io/github/license/andrewtavis/howmany.svg)](https://codeberg.org/andrewtavis/howmany/src/branch/main/LICENSE.txt)
[![coc](https://img.shields.io/badge/coc-Contributor%20Covenant-ff69b4.svg)](https://codeberg.org/andrewtavis/howmany/src/branch/main/.forgejo/CODE_OF_CONDUCT.md)

### Wikidata powered comparisons

**howmany** is a Python package that leverages the [Wikidata](https://www.wikidata.org/) [REST API](https://www.wikidata.org/wiki/Wikidata:REST_API) to easily find and compare the dimensions of any object. You can use howmany to find the answers to questions including:

- How tall is the [Eiffel Tower](https://www.wikidata.org/wiki/Q243)?
- How many [association football pitches](https://www.wikidata.org/wiki/Q8524) would fit inside [Germany](https://www.wikidata.org/wiki/Q183) (or that giant new wind farm)?
- And eventually anything else that [Wikidata](https://www.wikidata.org/) has dimensions for!

Of note is that howmany can also do unit (ex: m <-> km) and dimension (ex: area <-> length x width) conversions during comparison calculations.

## Contents

- [Maintenance](#maintenance)
- [Installation](#installation)
- [Examples](#examples)
- [Development environment](#development-environment)
- [To-Do](#to-do)

# Maintenance

`howmany` is maintained at [codeberg.org/andrewtavis/howmany](https://codeberg.org/andrewtavis/howmany). Please visit this remote repository for issues and pull requests.

# Installation

`howmany` is available for installation via [uv](https://docs.astral.sh/uv/) (recommended) or [pip](https://pypi.org/project/howmany/).

### For Users

```bash
# Using uv (recommended - fast, Rust-based installer):
uv pip install howmany

# Or using pip:
pip install howmany
```

### For Development Build

```bash
git clone https://codeberg.org/andrewtavis/howmany.git
# git clone https://codeberg.org/<your-username>/howmany.git
cd howmany

# With uv (recommended):
uv sync --all-groups  # install all dependencies
source .venv/bin/activate  # activate venv (macOS/Linux)
# .venv\Scripts\activate  # activate venv (Windows)

# Or with pip:
python -m venv .venv  # create virtual environment
source .venv/bin/activate  # activate venv (macOS/Linux)
# .venv\Scripts\activate  # activate venv (Windows)
pip install -e .
```

```python
import howmany
```

<sub><a href="#top">Back to top.</a></sub>

# Examples

See the [example Jupyter notebook](https://codeberg.org/andrewtavis/howmany/src/branch/main/examples/howmany_examples.ipynb) for full examples.

```py
import howmany
from howmany.utils import (
    float_to_str,
    get_wd_ent_label,
    get_wd_ent_prop_amount,
    get_wd_ent_prop_unit,
)
```

### Getting labels, amounts and units

```py
eiffel_tower_qid = "Q243"
height_pid = "P2048"

eiffel_tower_label = get_wd_ent_label(qid=eiffel_tower_qid)
eiffel_tower_height = get_wd_ent_prop_amount(qid=eiffel_tower_qid, pid=height_pid)
eiffel_tower_height_unit = get_wd_ent_prop_unit(qid=eiffel_tower_qid, pid=height_pid)

print(
    f"The {eiffel_tower_label} is {round(eiffel_tower_height)} {eiffel_tower_height_unit}s tall."
)
# The Eiffel Tower is 324 metres tall.
```

### Simple comparisons of Wikidata items

```py
germany_qid = "Q183"
soccer_field_qid = "Q8524"
area_pid = "P2046"

soccer_fields_in_germany_dict = howmany.compare(
    containers=germany_qid, entities=soccer_field_qid, pid=area_pid
)

for k in soccer_fields_in_germany_dict.keys():
    amount = round(soccer_fields_in_germany_dict[k]["amount"], 2)
    print(
        f"You could fit {amount:,} {soccer_fields_in_germany_dict[k]['entity']}es inside {k}."
    )

# You could fit 50,453,300.88 association football pitches inside Germany.

germanies_in_soccer_fields_dict = howmany.compare(
    containers=soccer_field_qid, entities=germany_qid, pid=area_pid
)

for k in germanies_in_soccer_fields_dict.keys():
    amount = float_to_str(f=germanies_in_soccer_fields_dict[k]["amount"])
    print(
        f"You could fit {amount} {germanies_in_soccer_fields_dict[k]['entity']}s inside an {k}."
    )

# You could fit 0.0000000198 Germanys inside an association football pitch.
```

### Comparisons of Wikidata items with predefined amounts

```py
# Variables defined above...
giant_new_wind_farm_label = "giant new wind farm"
area_of_giant_new_wind_farm = 50
unit_of_giant_new_wind_farm_area = "square kilometre"

soccer_fields_in_giant_new_wind_farm_dict = howmany.compare(
    containers=giant_new_wind_farm_label,
    container_amounts=area_of_giant_new_wind_farm,
    container_units=unit_of_giant_new_wind_farm_area,
    entities=soccer_field_qid,
    pid=area_pid,
)

for k in soccer_fields_in_giant_new_wind_farm_dict.keys():
    amount = round(soccer_fields_in_giant_new_wind_farm_dict[k]["amount"], 2)
    print(
        f"You could fit {amount:,} {soccer_fields_in_giant_new_wind_farm_dict[k]['entity']}es inside the {k}."
    )

# You could fit 7,054.67 association football pitches inside the giant new wind farm.
```

### Comparisons across lists of containers or entities

```py
# Variables defined above...
import matplotlib.pyplot as plt
import seaborn as sns

all_german_state_qids = ["Q64", ...]
saarland_qid = "Q1201"

saarlands_in_german_states_dict = howmany.compare(
    containers=all_german_state_qids, entities=saarland_qid, pid=area_pid
)

# Code to order labels and area ratios...

ax = sns.barplot(
    x=german_states_desc_saarland_area, y=german_state_desc_areas_in_saarlands
)
ax.set_title("Area of German States in Saarlands", size=18)
ax.set(xlabel="German State", ylabel="Area (Saarlands)")
ax.bar_label(ax.containers[0])
ax.xaxis.label.set_size(14)
ax.yaxis.label.set_size(14)
plt.xticks(rotation=45)

plt.show()
```

<div align="center">
  <a href="https://codeberg.org/andrewtavis/poli-sci-kit/raw/branch/main/examples/output_images/bar_german_states_by_saarland_area.png"><img src="https://codeberg.org/andrewtavis/poli-sci-kit/raw/branch/main/examples/output_images/bar_german_states_by_saarland_area.png" width=618 height=335></a>
</div>

<sub><a href="#top">Back to top.</a></sub>

# Development environment

Please follow the steps below to set up your development environment for howmany contributions.

### Clone repository

```bash
# Clone your fork of the repo into the current directory.
git clone https://codeberg.org/<your-username>/howmany.git
# Navigate to the newly cloned directory.
cd howmany
# Assign the original repo to a remote called "upstream".
git remote add upstream https://codeberg.org/andrewtavis/howmany.git
```

- Now, if you run `git remote -v` you should see two remote repositories named:
  - `origin` (forked repository)
  - `upstream` (howmany repository)

### Environment

Create a virtual environment for howmany (Python `>=3.12`), activate it and install dependencies.

> [!NOTE]
> First, install `uv` if you don't already have it by following the [official installation guide](https://docs.astral.sh/uv/getting-started/installation/).

#### uv venv

```bash
uv sync --all-groups  # create .venv and install all dependencies from uv.lock

# Unix or macOS:
source .venv/bin/activate

# Windows:
.venv\Scripts\activate.bat # .venv\Scripts\activate.ps1 (PowerShell)
```

#### Conda

Download [Anaconda](https://www.anaconda.com/download) if you don't have it installed already.

```bash
conda env create --file environment.yaml
conda activate howmany-dev
uv pip install -r <(uv export --format requirements-txt)  # install all dependencies from uv.lock
```

> [!NOTE]
> If you change dependencies in `pyproject.toml`, regenerate the lock file with the following command:
>
> ```bash
> uv lock  # refresh uv.lock for reproducible installs
> ```

### pre-commit

After activating the virtual environment, set up [prek](https://prek.j178.dev/) for pre-commit hooks by running:

```bash
# In the project root:
prek install

# Then test the pre-commit hooks to see how it works:
uv run prek run --all-files
```

> [!NOTE]
> If you are having issues with prek and want to send along your changes regardless, you can ignore the pre-commit hooks via the following:
>
> ```bash
> git commit --no-verify -m "COMMIT_MESSAGE"
> ```

<sub><a href="#top">Back to top.</a></sub>

# To-Do

Please see the [contribution guidelines](https://codeberg.org/andrewtavis/poli-sci-kit/src/branch/main/CONTRIBUTING.md) if you are interested in contributing to this project. Work that is in progress or could be implemented includes:

- Expand the unit conversion process in [utils.py](https://codeberg.org/andrewtavis/poli-sci-kit/src/branch/main/src/howmany/utils.py)
- Keep requests below the [Wikidata REST API](https://www.wikidata.org/wiki/Wikidata:REST_API) rate limit in `howmany.compare()`
- Other suggestions welcome!

<sub><a href="#top">Back to top.</a></sub>

# Powered By

<div align="center">
  <br>
  <a href="https://www.wikidata.org/"><img height="175" src="https://codeberg.org/andrewtavis/howmany/raw/branch/main/.forgejo/resources/images/wikidata_logo.png" alt="Wikidata"></a>
  <br>
</div>

<sub><a href="#top">Back to top.</a></sub>
