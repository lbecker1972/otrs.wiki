# Meatco OTRS 5 Wiki

At Meatco we are using the community edition of OTRS 5. Since we are only using the helpdesk for internal customer, this is more than sufficient. 

To do the initial installation from source, I used the instructions from [here](http://doc.otrs.com/doc/manual/admin/stable/en/html/manual-installation-of-otrs.html). Ubuntu server does not come with selinux by default, so the first section of the instructions can be ignored. Also, copy the command line command below to install all the relevant perl modules. At Meatco we are using Postgresql so there was no need to install the mysql, ODBC or Oracle modules

    sudo apt install libgd-gd2-perl libgd-graph-perl libgd-text-perl libjson-xs-perl libnet-dns-perl libyaml-libyaml-perl libpdf-api2-simple-perl libtext-csv-xs-perl libxml-parser-perl libmail-imapclient-perl libnet-ldap-perl liblwp-useragent-determined-perl libapache2-reload-perl libnet-smtp-ssl-perl libnet-smtp-tls-butmaintained-perl libarchive-zip-perl libcrypt-eksblowfish-perl libcrypt-ssleay-perl libdbi-perl libdbd-pg-perl libencode-hanextra-perl libtemplate-perl libxml-libxml-perl libxml-libxslt-perl