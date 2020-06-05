Note: This is just to document and lend transparency into what I am working on for the infrastructure. Things are subject to change.

Currently the thinking is that there will be the main Django app in one container, web server in another, and Postgres in another.

Currently I am trying to make it so that for now at least there will be instructions to have a container hold the database at least so people don't have to install PostgreSQL locally.

Hopefully avoiding analysis paralysis, I am still trying to figure out what to use for the web server. uWSGI is sort of the "default" but it runs on python 2.7 and seems to be regarded as overly complicated. Nginx is the up-and-comer but also may be more than we need. By far the most popular web server to use with Django seems to be Gunicorn, so that is what I will be trying right now.