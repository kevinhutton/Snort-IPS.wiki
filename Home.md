Welcome to the Snort-IPS wiki!

# Using Snort as an Intrusion Prevention system 



### Setup Victim Webserver

##### Setup Ubuntu Desktop or Ubuntu server virtual machine which will host victim webserver.


Install apache webserver 


      sudo apt-get install apache2  apache2-utils


 By default , this will create your website root at `/var/html/www`. 

 Edit `index.html` to have the content you want.

 I change it to contain the single line `This is the victim webserver`

Enable apache http basic authentication

`vim /etc/apache2/sites-available/000-default.conf`

`Add the following block somewhere between the <VirtualHost> and </VirtualHost> tags :`


`<Directory "/var/www/html">`

  `AuthType Basic`

  `AuthName "Restricted Content"`

  `AuthUserFile /etc/apache2/.htpasswd`

  `Require valid-user`

`</Directory>`




       
      
      
    