Although the app contains the essentials seed data to setup a development environment it is far from reproducing the state of next.donalo.org at the time of writing. It lacks all images, logos and copies which makes the `db/seeds.rb` unsuitable to set up a new production server.

The shortcut we have taken to make it to the deadline while still make it possible debug things in development as if it was a staging server is to import a database and filesystem backup taken from next.donalo.org.

Download the [backup](https://coopdevs.maadix.org/nextcloud/index.php/s/aXCQdNspWjscFSF) and follow the steps. Note this link requires access to Coopdevs' NextCloud.

## How to restore the backup

First extract all files into a known location in your system. You can do so by running:

```
$ mkdir ~/Downloads/next_donalo_backup/
$ tar xvzf ~/Downloads/next_donalo_backup.tar.gz -C ~/Downloads/next_donalo_backup/
```
Note that all commands in this page assume your current directory is the app's root folder.

### Database

Now, to restore the backup execute:

```
$ docker-compose up
```

And from a **new** terminal:

```
$ docker-compose exec -T mysql mysql -u root -psecret < ~/Downloads/next_donalo_backup/next_donalo_backup.sql
```

Keep in mind that the data the app will show one boot is the same as in next.donalo.org. That includes user accounts so you'll need to login as you do on that host. You'll find it all in Bitwarden as usual.

### Images

Now you need to copy all files except `next_donalo_backup.sql` into `public/system/`. With the files extracted you can copy the assets into the app running:

```
$ cp -R ~/Downloads/next_donalo_backup/. public/system/.
```

and now simply get rid of the DB dump:

```
$ rm public/system/next_donalo_backup.sql
```
