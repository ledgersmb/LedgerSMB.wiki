# Testing LedgerSMB

LedgerSMB includes tests which allow confirmation of a successful installation and enable bugs to be caught during development. All code contributions submitted via Github are automatically tested using [Travis CI](https://travis-ci.com/) before being merged.

During development - of code, or new tests - it can be useful to run the test suite locally. LedgerSMB provides a [Docker Compose](https://docs.docker.com/compose/) based test and development infrastructure to get up-and-running quickly.

# Installation on Debian 9

The following steps will install LedgerSMB test infrastructure on a fresh Debian 9 (Stretch) system.


```
## Installation on new Debian 9 Stretch machine
## Tested 24 December 2017 by Nick Prater

# Install base packages
apt update
apt upgrade
apt dist-upgrade
apt install git curl

# Install docker-compose
# Needs more recent docker-compose than provided by distribution
# Check for latest version number before running
# see: https://docs.docker.com/compose/install/#install-compose
curl -L \
  https://github.com/docker/compose/releases/download/1.18.0/docker-compose-`uname -s`-`uname -m` \
  -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose

# Install docker
# Needs more recent docker than shipped by distribution
# see: https://docs.docker.com/engine/installation/linux/docker-ce/debian/#set-up-the-repository
apt install \
  apt-transport-https \
  ca-certificates \
  curl \
  gnupg2 \
  software-properties-common
curl -fsSL https://download.docker.com/linux/$(. /etc/os-release; echo "$ID")/gpg | sudo apt-key add -
add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/$(. /etc/os-release; echo "$ID") \
   $(lsb_release -cs) \
   stable"
apt update
apt install docker-ce

# Add a user `lsmb-dev` for development
adduser lsmb-dev # answer prompts
adduser lsmb-dev docker

# Install lsmb repositories
# As development user
su - lsmb-dev
git clone https://github.com/ledgersmb/LedgerSMB.git ledgersmb
git clone https://github.com/ledgersmb/ledgersmb-dev-docker.git

# Install dojo
cd ledgersmb
git submodule init
git submodule update

# Use config for 'unbuilt' dojo
cp ~/ledgersmb/conf/ledgersmb.conf.unbuilt-dojo ~/ledgersmb/ledgersmb.conf

# Create a directory for screenshots
mkdir ~/ledgersmb/screens

# Adjust permissions so that tests run
chmod ugo+rwx ~/ledgersmb/t/data   # so that test t/12-sysconfig.t runs
chmod ugo+rwx ~/ledgersmb/screens  # so we can write screenshots

# Start Ledgersmb containers
cd ~/ledgersmb
export LSMB_DEV_VERSION=master
docker-compose -f ~/ledgersmb-dev-docker/docker-compose.yml down  # stop if already running
docker-compose -f ~/ledgersmb-dev-docker/docker-compose.yml up -d # start
```

# Running Tests

The following steps will run the full test suite, skipping those tests tagged with `@wip` which are still being developed and expected to fail. It's useful to script these steps so they run consistently on each test run.

```
# Start clean Docker containers
# Ensures and code changes are picked up and provides a
# consistent starting point for tests
docker-compose -f ~/ledgersmb-dev-docker/docker-compose.yml down  # stop if already running
docker-compose -f ~/ledgersmb-dev-docker/docker-compose.yml up -d # start

# Clean database before running development tests.
# If previous test run failed and final tests
# were skipped, the test database gets left behind, which
# would cause test failures and errors to be reported.
docker exec -ti postgres-lsmb-master-devel psql -U postgres -c \
  'DROP DATABASE IF EXISTS "lsmbtestdb"'

# Ensure necessary perl modules are installed
# In case recent commits have introduced new dependencies
docker exec -ti --user=root lsmb-master-devel \
      cpanm \
      --quiet --notest \
      --with-develop \
      --with-feature=starman \
      --with-feature=latex-pdf-ps \
      --with-feature=openoffice \
      --with-feature=xls \
      --with-feature=edi \
      --installdeps .

# Run standard and development tests
# Skip tests tagged with @wip which are unfinished and would fail
docker exec -ti lsmb-master-devel prove \
  --pgtap-option dbname=lsmbtestdb \
  --feature-option tags=~@wip \
  -r t/ xt/
```

# Results

All being well, after running the tests you should see a message `All tests successful.` and `Result: PASS`. If not, examine the test output to see what went wrong. Adding a `-v` option to the `prove` command will display each step within each test.

The tests exercise various failure conditions to ensure they are handled correctly (for example missing directories and faulty sql modules) so it is normal to see some error messages displayed on the console.

## Transient Errors

Occasionally the BDD tests in `xt/66-cucumber` produce spurious errors. This is understood to be caused by the underlying DOM within the test browser being altered once the test is running. This is a timing issue and as such is difficult to replicate. If you encounter this issue, running the tests again will usually be successful. A typical error message is:

```
# #   Failed test 'Test compiled'
# #   at /usr/local/share/perl/5.24.1/Test/BDD/Cucumber/Executor.pm line 447.
# # Error while executing command: getElementTagName: An element command failed because the referenced element is no longer attached to the DOM.: {"errorMessage":"Element is no longer attached to the DOM","request":{"headers":{"Accept":"application/json","Connection":"TE, close","Content-Length":"2","Content-Type":"application/json; charset=utf-8","Host":"selenium:4422","TE":"deflate,gzip;q=0.3","User-Agent":"libwww-perl/6.15"},"httpVersion":"1.1","method":"GET","url":"/name","urlParsed":{"anchor":"","query":"","file":"name","directory":"/","path":"/name","relative":"/name","port":"","host":"","password":"","user":"","userInfo":"","authority":"","protocol":"","source":"/name","queryKey":{},"chunks":["name"]},"urlOriginal":"/session/54361530-e8b3-11e7-8f5e-4b60b5851240/element/:wdc:1514124257863/name"}} at /usr/local/share/perl/5.24.1/Selenium/Remote/Driver.pm line 327.
# #  at /usr/local/share/perl/5.24.1/Selenium/Remote/Driver.pm line 327.
```

## After an error

If a test step fails, it is likely that the remaining test suite will not complete successfully and cruft will be left behind (for example the `lsmbtestdb` database, which is ordinarily dropped after a successful test run). To ensure a consistent environment, it's important to run the clean-up steps before each `prove` command as shown in the instructions above.


# Capturing Screenshots

When debugging a failing browser-based test, such as those in `xt/66-cucumber` it can be useful to capture "screenshots" from the virtual browser at each step of the test. This can be enabled be editing 
`t/.pherkin.yaml` and setting:

```
    pre-step: 1
    post-step: 1
    pre-scenario: 1
    post-scenario: 1
```

Using the default configuration, screenshots are written to the `screens/` directory, but this can be altered by changing the `screenshots_dir` directive in `t/.pherkin.yaml`.


# Configuration Files

* `t/.proverc` : configures how to run the tests for each file extension (.t, .pg, .feature)
* `t/.pherkin.yaml` : configures browser testing, including screenshots
* `t/testrules.yml` : configures the order in which tests are run, and which can be run in parallel
* `~/ledgersmb-dev-docker/docker-compose.yml` : configuration, including environment variables, used to start the docker containers


# Running Specific Tests

In general, it is possible to run individual tests by specifying them to the `prove` command. For example:

```docker exec -ti lsmb-master-devel prove --pgtap-option dbname=lsmbtestdb xt/07-pod.t```

However, note that some tests require special database setup and must be bookended by `xt/40-dbsetup.t` and `xt/89-dropdb.t`. These sequencing rules are defined in `t/testrules.yml`.


# Useful Docker commands

## Show running containers
`docker ps`

## Stop ledgersmb containers
`docker-compose -f ~/ledgersmb-dev-docker/docker-compose.yml down`

## Update docker containers
`docker-compose -f ~/ledgersmb-dev-docker/docker-compose.yml pull`


# Contributing tests

See documentation online at https://ledgersmb.org/content/writing-tests and in the following README files:

* `t/README.md` [github](https://github.com/ledgersmb/LedgerSMB/blob/master/t/README.md)
* `xt/66-cucumber/README.md` [github](https://github.com/ledgersmb/LedgerSMB/blob/master/xt/66-cucumber/README.md)
