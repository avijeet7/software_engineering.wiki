Installation instructions
=========================

## Server Setup:
BodhiTree is currently using Django 1.5.2. We use gunicorn server (multiple workers) to serve dynamic content, and an nginx server to serve static/media content. 

The requests to the website initially come to the nginx server. If the request is for media/static content, it's served directly. Otherwise, it is forwarded to the gunicorn server.


## Project Installation Instructions

1. Install python, mysql, pip, virtualenv, memcached
   ```bash
       sudo apt-get install python-dev libmysqlclient-dev mysql-server python-pip memcached
       sudo pip install virtualenv
   ```

2. Make a virtual environment: inside this, you can install all the python softwares (like django).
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
       git clone https://github.com/chebrolu/elearning_academy.git
   ```


5. Change directory to elearning_academy and install the packages listed in "requirements.txt".
   ```bash
       cd elearning_academy  
       pip install -r requirements.txt
   ```

6. Setup database using mysql
   ```bash
       mysqladmin create DB_NAME -u USERNAME -p 
   ```

7. Install ffprobe from http://ffmpeg.org/download.html . This is required in getting duration of the video lectures.

8. Create grader/safeexex using the makefile present in sandbox folder.
   ```bash
       cd sandbox  
       make  
       cd ..
   ```

9. Make a copy of **elearning_academy/settings.ini.sample** to **elearning_academy/settings.ini**.  
   Edit this settings.ini file and add information of database name, username, password etc.
   ```bash
       cp elearning_academy/settings.ini.sample elearning_academy/settings.ini  
       EDIT elearning_academy/settings.ini
   ```

10. Create tables using django build-in commands.
   ```bash
       ./manage.py syncdb      <-- this might give some error; ignore and procede to next line
       ./manage.py migrate courseware  
       ./manage.py migrate  
       ./manage.py syncdb
   ```

11. You can try running the Django server: **this doesn't use gunicorn, it is just a single threaded server. Gunicorn server is preferred due to multi-threading.**
   ```bash
       ./manage.py runserver 127.0.0.1:9000  
   ```
 
 This runs the server in port 9000

From now on, whenever you want to run the Django server, just activate virtualenv and use this runserver command.

## Configuring gunicorn
#### Don't start the Django server when running gunicorn server.

Gunicorn is preferred to Django server due to its multithreading. A sample usable gunicorn configuration is given in **gunicorn.conf.py**. Main points in this configuration is:  
 * The default number of workers are set as **10** (threads are serving dynamic content).
 * The default ip:port is set as **127.0.0.1:9090**  

To start this server **instead of the Django server**, use the commands:
```bash
    pkill gunicorn  
    nohup gunicorn elearning_academy.wsgi --daemon -c gunicorn.conf.py \ 
    --log-level debug --reload &
```

First command kills all the currently running gunicorn processes. Second command starts the server as per the configuration given in gunicorn.conf.py.  

 **The script, "start.sh" will start this gunicorn server.** So simply execute it instead of the above commands.
```bash
    ./start.sh
```

## Configuring nginx
Let the base Django server **OR** the gunicorn server run in port 9090. Nginx server should be configured to serve static and media content, and to act as a proxy to the above django/gunicorn server. If the request is for a static/media content, nginx will serve it directly; otherwise it forwards the request to the django/gunicorn server.

First install nginx.
```bash
    sudo apt-get install nginx
```

A sample nginx server configuration is given as **bodhitree_nginx.conf**. In the file, the places to be configured (edited) are marked as  
 > \# EDIT HERE: instruction to edit.  

In this configuration, nginx server listens to port 80 and proxy-passes to port 9090 in 127.0.0.1, which is supposed to be served by django/gunicorn.

Put the configuration file in **/etc/nginx/sites-available/**.  
Make a symbolic link to this file in **/etc/nginx/sites-enabled/**, to enable the server.
```bash
    sudo cp bodhitree_nginx.conf /etc/nginx/sites-available/
    cd /etc/nginx/sites-enabled
    sudo ln -s ../sites-available/bodhitree_nginx.conf
    sudo service nginx restart
```

Now you can access the site at  
If nginx listens on port 80 - [http://localhost/](http://localhost/)  
Otherwise - [http://localhost:wxyz](http://localhost:wxyz), where wxyz is the port in which nginx is listening.