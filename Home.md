Welcome to the Snort-IPS wiki!

# Using Snort as an Intrusion Prevention system 

### Setup Victim Webserver

##### Setup Ubuntu Desktop or Ubuntu server virtual machine which will host victim webserver.
* Machine should have 2 virtual adapters



##### Install apache webserver 


      sudo apt-get install apache2  apache2-utils


 By default , this will create your website root at `/var/html/www`. 

 Edit `index.html` to have the content you want.

 I change it to contain the single line `This is the victim webserver`

##### Enable apache http basic authentication

`vim /etc/apache2/sites-available/000-default.conf`

`Add the following block somewhere between the <VirtualHost> and </VirtualHost> tags :`


`<Directory "/var/www/html">`

  `AuthType Basic`

  `AuthName "Restricted Content"`

  `AuthUserFile /etc/apache2/.htpasswd`

  `Require valid-user`

`</Directory>`

##### Add Credentials 

We will use username:web and password:web


`sudo htpasswd /etc/apache2/.htpasswd web`

##### Restart Apache Webserver

`sudo /etc/intit.d/apache2 restart`

The page should be available at `192.168.248.3`

       
      
      
    