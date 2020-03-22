started with full raspian install - will used as a web browser too

http://raspberry.io/wiki/how-to-get-python-on-your-raspberrypi/

most of the following were already installed
--installed python-dev

--sudo apt-get install python-dev

--https://www.raspberrypi.org/documentation/linux/software/python.md

--installed pip3

--sudo apt-get install python3-pip

--installed pip

--sudo apt-get install python-pip

sudo apt-get install libudev-dev libusb-dev python


##created a virtual environment

pip install flask

pip install bokeh

pip install bluepy

to here:

pip install pyusb

pip install psycopg2

pip install pandas

pip install plotly

deactivate env

##install apt packages

sudo apt install postgresql libpq-dev postgresql-client postgresql-client-common -y

nb when creating postgres user - agree that pi should be a super user

https://opensource.com/article/17/10/set-postgres-database-your-raspberry-pi

https://bokeh.pydata.org/en/latest/docs/reference/models/glyphs/multi_line.html

sudo apt install libglib2.0-dev



getting uuid etc

Mac 00:22:D0:2A:7F:99

Heart Rate 0x180D

Python



1. Edit the PostgreSQL config file /etc/postgresql/11/main/postgresql.conf to uncomment the listen_addresses line and change its value from localhost to *. Save and exit.

2. Edit the pg_hba config file /etc/postgresql/11/main/pg_hba.conf to change 127.0.0.1/32 to 0.0.0.0/0 for IPv4 and ::1/128 to ::/0 for IPv6. Save and exit.

3. Restart the PostgreSQL service: sudo service postgresql restart.

ifconfig to find ip address

192.168.1.11

=======

updated and upgraded on 24 August 2019 at 10:23

sudo apt install apache2 -y

https://www.w3schools.com/nodejs/nodejs_raspberrypi.asp


