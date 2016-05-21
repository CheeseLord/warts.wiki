# Setup

## Initial setup

```bash
sudo pip install virtualenv --upgrade
```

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