In order to upgrade Mediawiki, these might involve a db migration.

# Step 0: you will need to be a sudo user

We are using CentOs hardened with SELinux

```
sudo -i
vim /etc/groups
```
Add the username to the admins group.

They will need to logout, and then log back in to have this privilege.

# Step 1: Backup the DB

```
cd /opt/backup/scripts
./backupNow
```

Using the backup scripts that have been setup

# Step 2: Backup the MediaWiki dir and the db for quick recovery if needed

Make a copy of the MediaWiki dir

Make a db dump of the db

# Step 3: download the update for mediawiki and copy over the extensions

You might the newer versions of this.

# Step 4: relink all the files in the configuration directory

The configuration LocalSettings.php lives in /etc/mediawiki

Main site

/opt/mediawiki


# If you need to restore

* Restore the mediawiki dir
* Restore the links
* Restore the DB

## Restore the DB

```
tar -xvf your_backup_tarball
mysql brigopedia_wiki -hmysql2.dipr.partners.org -u$DB_USER -p$DB_PASSWORD < /opt/backup/data/mysql.bck
```