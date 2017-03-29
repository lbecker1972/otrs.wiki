# Meatco OTRS 5 Wiki

At Meatco we are using the community edition of OTRS 5. Since we are only using the helpdesk for internal customer, this is more than sufficient. 

To do the initial installation from source, I used the instructions from [here](http://doc.otrs.com/doc/manual/admin/stable/en/html/manual-installation-of-otrs.html). Ubuntu server does not come with selinux by default, so the first section of the instructions can be ignored. 

Below follows the steps I executed to do the installation.

## Step 1: Extract and copy the source

Extract source code and move it to the directory it will be run from

     shell> tar xf otrs-5.0.16.tar.gz
     shell> sudo mv otrs-5.0.16 /opt/otrs

## Step 2: Install the perl modules

Install all the required perl modules by running the command below.

    sudo apt install libgd-gd2-perl libgd-graph-perl libgd-text-perl libjson-xs-perl libnet-dns-perl libyaml-libyaml-perl libpdf-api2-simple-perl libtext-csv-xs-perl libxml-parser-perl libmail-imapclient-perl libnet-ldap-perl liblwp-useragent-determined-perl libapache2-reload-perl libnet-smtp-ssl-perl libnet-smtp-tls-butmaintained-perl libarchive-zip-perl libcrypt-eksblowfish-perl libcrypt-ssleay-perl libdbi-perl libdbd-pg-perl libencode-hanextra-perl libtemplate-perl libxml-libxml-perl libxml-libxslt-perl

You can confirm that all the perl modules are install by running the following command:

    shell> /opt/otrs/bin/otrs.CheckModules.pl

_Note:_ The mysql, ODBC and Oracle modules are not need. Meatco runs Postgresql

## Step 3: Create the otrs user

Create the otrs user with the following command

    shell> sudo useradd -d /opt/otrs -c 'OTRS user' otrs

And add the user to the webserver group with 

    shell> sudo usermod -G www-data otrs
    
## Step 4: Activate OTRS Configuration

"Activate" the main configuration of OTRS by running the following commands

    shell> cd /opt/otrs/
    shell> cp Kernel/Config.pm.dist Kernel/Config.pm
    shell> cp Kernel/Config.pod.dist Kernel/Config.pod

## Step 5: Confirm the core modules

Confirm that the key modules are install by running the following commands and confirming the displayed response:

    shell> perl -cw /opt/otrs/bin/cgi-bin/index.pl
    /opt/otrs/bin/cgi-bin/index.pl syntax OK
    
    shell> perl -cw /opt/otrs/bin/cgi-bin/customer.pl
    /opt/otrs/bin/cgi-bin/customer.pl syntax OK
    
    shell> perl -cw /opt/otrs/bin/otrs.Console.pl
    /opt/otrs/bin/otrs.Console.pl syntax OK

## Step 6: Install and configure apache2

Install the apache2 web server and perl cgi modules with:

    shell> sudo apt install apache2 libapache2-mod-perl

For apache2 to load the otrs web application, the otrs modules must be included in the apache modules folders. This can be done by creating a symbolic link in the appropriate apache2 config folders to the relavent otrs config file. This is done as follows:

    shell> cd /etc/apache2/sites-enabled/
    shell> sudo ln -s /opt/otrs/scripts/apache2-httpd.include.conf zzz_otrs.conf

To run otrs some specific apache2 modules must be activated. Activate them as follows:

    shell> sudo a2enmod perl
    shell> a2enmod deflate
    shell> a2enmod filter
    shell> a2enmod headers

## Step 7: Set otrs file permission

Run the following commands:

    shell> cd /opt/otrs
    shell> sudo bin/otrs.SetPermissions.pl --web-group=www-data

## Step 8: Restart apache2

Restart apache2 to load all of the new configurations

    shell> sudo service apache2 restart

## Step 9: Configure the database

Configure the database by using the web installer provided by otrs. It can be found at [http://otrs_server_address/otrs/installer.pl](http://otrs_server_address/otrs/installer.pl)

Of course you have to replace "otrs_server_address" with the appropriate address of your server. Also skip the configuration of the e-mail server. It expect you to configure both incoming and outgoing mail, but we will only be using the outgoing mail option.

## Step 10: First login

Log in to the OTRS administration portal with the root@localhost account and the password found at the end of Step 9. Change to password on the root@localhost administrative account password to the Meatco super secret password. Also create an administrative account for normal administrative usage as usage of the roor@localhost account is not recommended by otrs.

## Step 11: Start the OTRS daemon

The OTRS daemon must be run with the otrs user account. Although the otrs user account was already created, no password was set to it. Create a password (use the super secret Meatco password) for the otrs account as follows:

    shell> sudo passwd otrs

Once the user account is created, change to the account and start the daemon.

    shell> su otrs
    shell> cd /opt/otrs/bin
    shell> ./otrs.Daemon.pl start

One can test of the daemon is running by executing the following command:

    shell> ./otrs.Daemon.pl status
    
    Daemon started

Even though the daemon may be running, the browser may still show that the daemon is not running. This is a bug in the otrs software and one can get around it by stopping and starting the daemon as follows:

    shell> ./otrs.Daemon.pl stop
    shell> ./otrs.Daemon.pl start

## Step 12: Install the cron job

Otrs runs a cron job every five minutes to ensure that the otrs Daemon is running. To accomplish this the relevant cron files first have to be made active like so:

    shell> cd /opt/otrs/var/cron
    shell> cp aaa_base.dist aaa_base
    shell> cp otrs_daemon.dist otrs_daemon

Schedule the cron jobs by running the following command:

    shell> /opt/otrs/bin/Cron.sh start

That is it! Basic installation concluded. Now for the configuration!
