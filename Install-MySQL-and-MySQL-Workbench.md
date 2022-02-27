# Install Mysql

1. Install the mysql package with the `yay -S mysql` or `yay -S mariadb` command. 
2. Run the next command: `sudo systemctl start mysqld`

   This might be throwing an error, something UGLY. Like this:

   _Job for mariadb.service failed because the control process exited with error code._
   _See “systemctl status mariadb.service” and “journalctl -xe” for details._

3. If you had this, then simply just initialize the directory with this command:

   `$ sudo mysql_install_db --user=mysql --basedir=/usr --datadir=/var/lib/mysql`

If you get something like: 
_Installing MariaDB/MySQL system tables in ‘/var/lib/mysql’ …_

on your terminal, then congratulations!

4. Finally, run the next command:

   `sudo systemctl start mysqld && sudo mysql_secure_installation`

    Some questions will appear that you must answer to configure mariadb.

# Install Workbench

1. Run the next command: 

    `yay -S mysql-workbench `

# Configure Workbench

1. Click in the plus icon next to MySQL Connections phrase. Configure with the dates that you need:
![2022-02-27-154054_1920x1050_scrot](https://user-images.githubusercontent.com/15850143/155895419-af973376-420e-4622-8aab-f544fa417082.png)

2. Click in Test conection.

For more information see the [next](https://medium.com/@rshrc/mysql-on-manjaro-973e4bfc4f05) page.   