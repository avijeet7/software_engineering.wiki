Installation instructions
=========================

## Server Setup:
Course Registration System is currently using Django 1.8.6 and Django Rest Framework 3.2.3

## Project Installation Instructions

1. Install python, mysql, pip, virtualenv
   ```bash
       sudo apt-get install python-dev libmysqlclient-dev mysql-server python-pip memcached
       sudo pip install virtualenv
   ```

2. Create a folder for the setup and make a virtual environment: inside this, you can install all the python softwares (like django).
   ```bash
       virtualenv venv
   ```

3. Activate virtual environment
   ```bash
       source venv/bin/activate
   ```

   After activating, all python-pip softwares you install using the current terminal will be installed in this virtual environment. Install all the softwares required for the project (commands given below) in this virtual environment. Whenever you want to run the project in local django server, first activate this virtual environment.

4. Clone the github repository
   ```bash
       git clone https://github.com/avijeet7/software_engineering
   ```


5. Change directory to elearning_academy and install the packages listed in "requirements.txt".
   ```bash
       cd software_engineering
       pip install -r requirements.txt
   ```

6. Setup database using mysql
   ```bash
       mysqladmin create DB_NAME -u USERNAME -p 
   ```

9. Edit this settings.py file present in "/software_engineering/test1/" and add information of database name, username, password etc. in the relevant places (located at the end of the file).


10. Create tables using django build-in command.
   ```bash
       ./manage.py migrate  
   ```
NOTE: The migrate command might fail once, please try to migrate twice so that the migrations as well as the updates in the migrations are correctly applied.

11. Run the Django server.
   ```bash
       ./manage.py runserver
   ```
 This runs the server in port 9000

From now on, whenever you want to run the Django server, just activate virtualenv and use this runserver command.