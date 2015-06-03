## Clone the master repository

If you haven't already:
```shell
% git clone git@github.com:opendatatrentino/dati.trentino.it ~/dati.trentino.it
% cd ~/dati.trentino.it
% git submodule init
% git submodule update
```

## Prerequisites

You'll need:

- A PostgreSQL database. *Note: Ckan only uses the default schema in the database*

  ```
  su - postgres -c psql
  ```

  ```sql
  create user ckan;
  alter user ckan password 'ckan';
  create database ckan owner ckan;
  ```

- A Solr index, with [ckan schema 2.0].
- A writable folder, for file uploads storage *(approx 12GB in current production)*

[ckan schema 2.0]: https://github.com/opendatatrentino/ckan/blob/master/ckan/config/solr/schema-2.0.xml


## Installing the application

Install required tools:
```shell
% pip install --user -I pip virtualenv
```

Create a virtualenv:
```shell
% virtualenv dti2x-production
% source dti2x-production/bin/activate
```

Install the application w/ dependencies:
```shell
% cd ~/dati.trentino.it
% ./install.sh
```

Update configuration:
```shell
% editor "$VIRTUAL_ENV"/etc/ckan/.passwords.ini
% "$VIRTUAL_ENV"/etc/ckan/compile.sh
```

Try running this:
```shell
% paster --plugin=ckan db --conf="$VIRTUAL_ENV"/etc/ckan/production.ini init
% paster --plugin=ckan serve "$VIRTUAL_ENV"/etc/ckan/production.ini
```

or, for simplicity:
```shell
% ~/dati.trentino.it/scripts/maintenance/run.sh
```

## Upgrading the application

First, download latest changes:
```shell
% cd ~/dati.trentino.it
% git fetch --tags
```

### Using tags

To checkout the version at a specific tag:
```shell
% git checkout -f <tag-name>
```

To list available tags:
```shell
% git tag
```

### Using the latest version

```shell
% git checkout -f origin/master
```

### Update sub-modules

In case there are new submodules, run:
```shell
% git submodule init
```
(you can safely run this even if there are no new submodules)

Checkout correct versions in the submodules:
```shell
% git submodule update
```

Check that everything is ok
```shell
% git status
```
Should report something like this:
```
# On branch master
nothing to commit (working directory clean)
```

### Install the application

Launch the install script
```shell
% ./install.sh
```

This will also rebuild configuration on top of the new configuration template.


## Database migration

See also [[migration_18dti_to_22a]] (just for reference: operations are not
required to do none of this).

Afer importing a database dump, it is required to rebuild the Solr index too.

This can be done with the following command:
```shell
% paster --plugin=ckan search-index --config="$VIRTUAL_ENV"/etc/ckan/production.ini rebuild
```


## Required configuration

These keys are required in the configuration file:

### Section ``[app:main]``

#### Database connection URL

```ini
sqlalchemy.url = postgresql://user:password@host:port/name
```

#### Site id

Changing this is only needed when sharing a Solr index
between multiple installations.
```ini
ckan.site_id = default
```

#### Email settings

```ini
email_to = you@yourdomain.com
error_email_from = paste@localhost
smtp.server = localhost
smtp.starttls = False
# smtp.user = your_username@gmail.com
# smtp.password = your_password
# smtp.mail_from =
```
You need to configure this in order for error notifications
to be sent.

#### Storage settings
```ini
ofs.impl = pairtree
ofs.storage_dir = /path/to/data
```
Must be configured to point to the uploads directory

#### Translations directory

```ini
ckan.i18n_directory = /path/to/translations-dir
```
Must be configured to point to the ``sources/translations`` directory
in the main repository.

#### Licenses file

```ini
licenses_group_url = file:///path/to/my/local/json-list-of-licenses.json
```
Must point to the ``licenses.json`` file in the main repository
(``conf/ckan/licenses.json``). It can either be linked or copied somewhere.

**Important:** this must be a complete URL, paths must include the
``file://`` schema.


## Cron jobs

There is a requirement to have a CSV/JSON export of the complete list
of datasets. Since generating it is quite a heavy task, the current
solution is to pre-generate those files via a cron job.

The expected URLs are:

* http://dati.trentino.it/misc/datasets.csv
* http://dati.trentino.it/misc/datasets.json

The commands to be run:

```
${VIRTUAL_ENV}/bin/paster --plugin=ckan db --config=${VIRTUAL_ENV}/etc/ckan/production.ini simple-dump-csv .../datasets.csv
${VIRTUAL_ENV}/bin/paster --plugin=ckan db --config=${VIRTUAL_ENV}/etc/ckan/production.ini simple-dump-json .../datasets.json
```

(of course, replace ``${VIRTUAL_ENV}`` with the actual virtual env path,
in the crontab)

The cron job should run at least daily. There is currently no way to check
whether the list needs updating, so it will be regenerated completely
each time the task is run.
