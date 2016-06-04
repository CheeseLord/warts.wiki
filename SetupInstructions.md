# Setup

## Initial setup

```bash
sudo pip install virtualenv --upgrade
```

Install Panda3D to your system Python. (Panda3D doesn't really support virtualenv, so we're using vext, which is a hack that makes Python packages from your system installation available in a virtualenv.)

Run `make`. This will take a while the first time and may print some warnings (TODO: figure out how to fix these).

## Each time you run the game

### To make sure all package dependencies are appropriately met

```bash
make
```

### To enter a virtualenv from which you can run the right Python

```bash
source venv/bin/activate # Enter virtual environment

# to deactivate the virtual environment run
deactivate
```

### Alternatively, to just run the game

```bash
{repository root}/warts
```