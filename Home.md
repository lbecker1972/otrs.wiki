# Meatco OTRS 5 Wiki

At Meatco we are using the community edition of OTRS 5. Since we are only using the helpdesk for internal customer, this is more than sufficient. 

To do the initial installation from source, I used the instructions from [here](http://doc.otrs.com/doc/manual/admin/stable/en/html/manual-installation-of-otrs.html). Ubuntu server does not come with selinux by default, so the first section of the instructions can be ignored. 

Below follows the steps I executed to do the installation.

## Step 1
Extract source code and move it to the directory it will be run from

     shell> tar xf otrs-5.0.16.tar.gz
     shell> sudo mv otrs-5.0.16 /opt/otrs

Install all the required perl modules by running the command below.

    sudo apt install libgd-gd2-perl libgd-graph-perl libgd-text-perl libjson-xs-perl libnet-dns-perl libyaml-libyaml-perl libpdf-api2-simple-perl libtext-csv-xs-perl libxml-parser-perl libmail-imapclient-perl libnet-ldap-perl liblwp-useragent-determined-perl libapache2-reload-perl libnet-smtp-ssl-perl libnet-smtp-tls-butmaintained-perl libarchive-zip-perl libcrypt-eksblowfish-perl libcrypt-ssleay-perl libdbi-perl libdbd-pg-perl libencode-hanextra-perl libtemplate-perl libxml-libxml-perl libxml-libxslt-perl

You can confirm that all the perl modules are install by running the following command:

    shell> /opt/otrs/bin/otrs.CheckModules.pl

_Note:_ The mysql, ODBC and Oracle modules are not need. Meatco runs Postgresql

Create the otrs user with the following command

    shell> sudo useradd -d /opt/otrs -c 'OTRS user' otrs

And add the user to the webserver group with 

    shell> sudo usermod -G www-data otrs

