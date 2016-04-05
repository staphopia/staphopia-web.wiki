### Add PostgreSQL 9.5 to `apt sources`

    sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ `lsb_release -cs`-pgdg main" >> /etc/apt/sources.list.d/pgdg.list'
    wget -q https://www.postgresql.org/media/keys/ACCC4CF8.asc -O - | sudo apt-key add -

### Prerequisite `apt-get install` Commands

    sudo apt-get update
    sudo apt-get install postgresql-9.5 postgresql-contrib-9.5 postgresql-server-dev-9.5 python-dev supervisor nginx graphviz libgraphviz-dev pkg-config

### Latest version of pip via easy_install 
Expect Following Warning: ...SSLContext object is not available. This prevents urllib3... Python is not at least 2.7.9

    curl https://bootstrap.pypa.io/get-pip.py | sudo -H python

#### Upgrade requests (may or may not get rid of the warning!)

    sudo -H pip install --upgrade requests[security]

#### Add Staphopia User (optional)
This step is optional, but the config files are setup for `/home/staphopia`. You will need to change accordingly.

    sudo -H useradd -d /home/staphopia -m -s /bin/bash -U staphopia

#### Clone the staphopia.com repository

    # As staphopia user
    cd
    git clone git@github.com:Read-Lab-Confederation/staphopia.com.git
    cd staphopia.com
    pip install --user -r requirements.txt

