## Issue

`pyani` may sometimes fail to run ANIm jobs on macOS because of an issue with the installed version of `mummer`. This problem may show up in several ways, e.g.:

- A failed `pytest` run:

```bash
% pytest -v                                                                                                                                                                               
================================== test session starts ==================================
platform darwin -- Python 3.9.12, pytest-7.1.2, pluggy-1.0.0 -- /Users/lpritc/opt/anaconda3/envs/pyani_py310/bin/python
[...]
tests/test_dependencies.py::test_run_nucmer FAILED
```

- An error when attempting to run `nucmer`, or another `mummer` tool, at the command-line

```bash
% nucmer                                                                                                                                                           [1:25:38]
zsh: /Users/<USER>/opt/anaconda3/envs/pyani_py310/bin/nucmer: bad interpreter: /usr/local/bin/perl: no such file or directory
```

## Cause

This issue arises because the specific `conda` build of `mummer` (`h770b8ee_9`) has a problem

```bash
% conda search mummer                                                                                                                                              [1:27:05]
Loading channels: done
# Name                       Version           Build  Channel
[...]
mummer                          3.23     h6de7cb9_11  bioconda
mummer                          3.23      h770b8ee_9  bioconda
```

## Fix

To resolve this issue, revert to build `h6de7cb9_11`:

```bash
% conda install mummer=3.23=h6de7cb9_11 -y
[...]
The following packages will be DOWNGRADED:

  mummer                                   3.23-h589c0e0_12 --> 3.23-h6de7cb9_11
[...]
% nucmer

  USAGE: nucmer  [options]  <Reference>  <Query>

Try '/Users/<USER>/opt/anaconda3/envs/pyani_py310/bin/nucmer -h' for more information.
``` 

This problem has been noted on the [`bioconda-recipes` issues page (#28209)](https://github.com/bioconda/bioconda-recipes/issues/28209)