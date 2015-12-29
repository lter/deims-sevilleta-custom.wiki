Server RAM, 2Gb (recommended, 12GB+)
Disk at 94% allocation, 86G out of 97G  consumed, increase alloc. Doubling to 200Gb advised.

Tidy up the server, an Ubuntu 14.04

* download deims from [d.o](http://drupal.org/project/deims), unpack/untar, install under /var/www
* PHP was not interpreted -- see about the LAMP stack, needed to finish the LAMP configuration -- following instructions: 
     sudo apt-get install php5 libapache2-mod-php5 php5-mcrypt php5-cli php5-curl  
* Clean URLS
     sudo a2enmod rewrite 
* Config PHP for better experience.  Changes: Old Value => New Value
     max_execution_time: 30  => 230
     max_input_time : 60 => 260
     memory_limit : 128M => 512M
     upload_max_filesize : 2M => 2000M
     max_file_uploads : 20 => 80
     post_max_size : 8M => 2000M  

* Enact LAMP config changes by 
     sudo service apache2 restart (done)

* MYSQL Prelims:
** Insert Deims-6 DB copy
      mysqldump sevdev2 | gzip | scp
      files folder copy
      load mysqld6 into deims d6  
      create sev deims d7; create a Drupal User 
      Make D7 instance; config init; owner changes; chmod, chown, etc.
      Adds <Directory> directive to apache conf. file
	Options Indexes FollowSymLinks MultiViews
        AllowOverride All
	Order allow,deny
	allow from all
	</Directory>(done)
