## Overall Strategy

Currently, we use [CircleCI](https://circleci.com/) to manage continuous integration for `pyani` development. We use [CodeCov](https://about.codecov.io/) to monitor test coverage and [CodeFactor](https://www.codefactor.io/) for automated code review.

Tests are managed using the [`pytest`](https://docs.pytest.org/en/7.1.x/) package, and the [`pytest-cov`](https://pypi.org/project/pytest-cov/) plugin to generate test coverage output.

Tests are run on demand for GitHub pull requests at the [`pyani` repository](https://github.com/widdowquinn/pyani), and weekly for the `master` branch.

The CircleCI config file is found at [.circleci/config.yml](https://github.com/widdowquinn/pyani/blob/master/.circleci/config.yml) under the repository root.

### Operating System and Python versions

We use pre-built CircleCI Docker convenience images as a base for testing. These are all based on Ubuntu. We use distinct images for each of the Python versions we test:

- Python 3.6: `cimg/python:3.6.9`
- Python 3.7: `cimg/python:3.7.10`
- Python 3.8: `cimg/python:3.8.9`
- Python 3.9: `cimg/python:3.9.5`
- Python 3.10: `cimg/python:3.10.1`

#### Test workflow definitions

As per DRY principles, the test workflows are defined once as a template, for `cimg/python:3.8.9`, and reused for each of the other Docker images (defined at the bottom of the `config.yml` file).

### Testing Environment Setup

The working directory for testing in each image is `~/repo`.

The first action is that `apt-get` is updated, and upgraded, to ensure the base package manager is up-to-date, as `apt-get` is then used to install third-party tools native to the system:

- `csh`
- `mummer`
- `ncbi-blast+`
- `fastani`
<!-- once Alembic support is merged in...
- `sqlite`
- `sqldiff`
-->

The unsupported, deprecated, legacy BLAST tool is not available through `apt-get` or any of the other package managers, so this is installed  as binaries downloaded from the NCBI FTP site.

```bash
curl -o legacy_blast.tar.gz ftp://ftp.ncbi.nlm.nih.gov/blast/executables/legacy.NOTSUPPORTED/2.2.26/blast-2.2.26-x64-linux.tar.gz
tar -zxf legacy_blast.tar.gz
echo 'export PATH=$PWD/blast-2.2.26/bin:$PATH' >> $BASH_ENV
source $BASH_ENV
```
`fastANI` is also unavailable through these routes.

```bash
wget https://github.com/ParBLiSS/FastANI/releases/download/v1.33/fastANI-Linux64-v1.33.zip
unzip fastANI-Linux64-v1.33.zip
echo 'export PATH=$PWD:$PATH' >> $BASH_ENV
source $BASH_ENV
fastANI -h
```

<!-- The required version of `sqlite` and `sqldiff` in general are also unavailable through `apt-get` and `conda`, so are built from binaries:

```bash
version=version-3.37.0
wget https://github.com/sqlite/sqlite/archive/refs/tags/${version}.tar.gz
tar xzf ${version}.tar.gz    ;#  Unpack the source tree into "sqlite"
mkdir bld                ;#  Build will occur in a sibling directory
cd bld                   ;#  Change to the build directory
../sqlite-${version}/configure      ;#  Run the configure script
make                     ;#  Run the makefile.
make sqlite3.c           ;#  Build the "amalgamation" source file
make test                ;#  Run some tests (requires Tcl)
echo "export PATH=~/repo/bld:$PATH" >> $BASH_ENV
source $BASH_ENV
echo $PATH
```
-->

Python/`pyani` dependencies are installed using `pip`. The `setuptools` and `virtualenv` packages are updated prior to dependency installation:

```bash
pip install --upgrade pip setuptools virtualenv
pip install -r requirements.txt
pip install -r requirements-dev.txt
pip install -r requirements-pip.txt
pip install -r requirements-pyqt-pip.txt
```

`pyani` is then installed from the repository using the `--editable` option:

```bash
pip install -e .
```

### Test Strategy

The `pytest` test suite includes integration tests (`test_subcmd_*.py`) and unit tests (the rest). Some tests take an appreciable time to execute on the CircleCI images and can cause the run to exceed the allowed time without a response. As a consequence, we subdivide the tests into _slow_ and _not slow_ tests, that are run separately. The _slow_ tests are mostly tests of the legacy scripts, and these are expected to be deprecated at some future date.

The tests are run as two distinct jobs:

```bash
python -m pytest -v -m "not slow" --cov=pyani --cov-report xml:.coverage_fast.xml
python -m pytest -v -m "slow" --cov=pyani --cov-report xml:.coverage_slow.xml
```

The tests write two difference coverage output files: `.coverage_fast.xml` and `.coverage_slow.xml`.

## Test Artifacts

Two kinds of test artifacts are produced: _test output_, and _coverage results_. All artifacts are exposed _via_ the CircleCI web interface.

The _test output_ is written to `tests/test_output`, and is the same output as would be written with local testing, using `pytest -v` at the command-line.

The _coverage_results_ are separate XML files for the _slow_ and _not slow_ tests. These are uploaded to CodeCov, where they are merged (see [this page](https://docs.codecov.com/docs/merging-reports) for details).

### Dependency Caching

We use [CircleCI's ability to cache dependendencies](https://circleci.com/docs/2.0/caching/). Each unique combination of Python version and requirements file is used to generate a cache of the `/home/circleci/.pyenv` directory, minimising redownload of Python dependencies. The cache key is defined as:

```text
pyani-dependencies-pip-{{ .Environment.CIRCLE_JOB }}-{{ .Branch }}-{{ checksum "requirements.txt" }}-{{ checksum "requirements-dev.txt" }}-{{ checksum "requirements-pip.txt" }}-{{ checksum "requirements-thirdparty.txt" }}-{{ checksum "requirements-fastani.txt" }}-{{ checksum "requirements-pyqt-conda.txt" }}-{{ checksum "requirements-pyqt-pip.txt" }}
```

which combines the `CIRCLE_JOB` environment variable (i.e. the job name) with the branch being tested, and checksums for each of the requirements files.