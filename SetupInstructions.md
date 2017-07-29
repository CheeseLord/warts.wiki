# Setup

## Install dependencies

### Misc packages

Install the following through your package manager:

* `git`
* `python` version 2.7
* `python-dev` (same version as Python)
* `pip` (the package may be called something like `python-pip`)

### virtualenv

Install virtualenv:

```bash
sudo -H pip install virtualenv --upgrade
```

### git-lfs

Install git-lfs. This is used to store game assets (large-ish binary files) outside of the main git repo but still access them as if they were part of the same tree.

* Go to https://git-lfs.github.com/
* Click the big obvious "Install" button.
* Select your preferred installation method and follow the instructions.

After installing the package, run:

```bash
git lfs install
```

### Panda3D

Install Panda3D to your system Python. (Panda3D doesn't really support virtualenv, so we're using vext, which is a hack that makes Python packages from your system installation available in a virtualenv.)

* Go to https://www.panda3d.org/.
* Click "Download".
* Select "Panda3D SDK for Developers".
* Choose the latest stable version.
* You should be taken to a page with a big, obvious button/link for your OS. Click it.
* Select the right one for your particular version and architecture (32-bit/64-bit -- on Linux systems, you can determine which one you have by running `uname -a`).

**Note:** Before you start messing around with the virtualenv and stuff, do the following quick check that Panda3D is installed correctly. Start Python, and try running `import panda3d`. If this doesn't work, see below under "Troubleshooting".

## Setup WaRTS

### Clone the repository

Run:

```bash
git clone https://github.com/CheeseLord/warts.git {warts}
```

where `{warts}` is the location where you want to put your git checkout.

**Note:** in below commands, I will continue to use `{warts}` to indicate the root of the git checkout.

### Setup commit hooks

Run:

```bash
cd {warts}
./bin/setup.sh
```

### Build the virtualenv

Run:

```bash
cd {warts}
make
```

This will take a little while the first time, and probably print the following error message:

```
  TEST FAILED: build/bdist.linux-x86_64/wheel/ does NOT support .pth files
  error: bad install directory or PYTHONPATH
  
  You are attempting to install a package to a directory that is not
  on PYTHONPATH and which Python does not read ".pth" files from.  The
  installation directory you specified (via --install-dir, --prefix, or
  the distutils default setting) was:
  
      build/bdist.linux-x86_64/wheel/
  
  and your PYTHONPATH environment variable currently contains:
  
      ''
  
  Here are some of your options for correcting the problem:
  
  * You can choose a different installation directory, i.e., one that is
    on PYTHONPATH or supports .pth files
  
  * You can add the installation directory to the PYTHONPATH environment
    variable.  (It must then also be on PYTHONPATH whenever you run
    Python and want to use the package(s) you are installing.)
  
  * You can set up the installation directory to support ".pth" files by
    using one of the approaches described here:
  
    https://setuptools.readthedocs.io/en/latest/easy_install.html#custom-installation-locations
  
  
  Please make the appropriate changes for your system and try again.
  
  ----------------------------------------
  Failed building wheel for vext.panda3d
```

This error message is expected and seems to be harmless. We believe it has to do with the somewhat janky package (`vext`) that we're using to pretend Panda3D is part of the virtualenv. (TODO: Figure out how to fix it.)

## Actually run the game

To start a server:

```bash
cd {warts}
./warts server
```

To start a client:

```bash
cd {warts}
./warts client
```

If someone else is running the server, then you'll need to pass their IP address to the client:

```bash
cd {warts}
./warts client --host 12.34.56.78
```

# Troubleshooting

## Panda3D

### Can't import Panda3D

If you have a second version of Python installed (such as Anaconda), you'll need to make sure you're not using it instead of the one you want. Try running `/usr/bin/python2.7` directly, and see if you can import panda3d in it. If so, then you can build the WaRTS virtualenv using:

```bash
make PYTHON=/usr/bin/python2.7
```