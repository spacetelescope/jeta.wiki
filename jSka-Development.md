# Development Notes

### Install

#### Setting Up CONDA (de)activate scripts

```bash
mkdir -p <conda_root>/envs/<env_name>/etc/conda
cd <conda_root>/envs/<env_name>/etc/conda
mkdir /activate.d
mkdir /deactivate.d
touch activate.d/env_vars.sh
touch deactivate.d/env_vars.sh
```

#### Added Environment Variables

```bash
export JSKA_INGEST_DIR=<path to ingest files>
export NAME_COLUMN=<msid name column>
export TIME_COLUMN=<time value column name>
export VALUE_COLUMN=<value column name>
```


### Creating Test Data

TBD

### Running

TBD