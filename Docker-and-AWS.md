Note: This is just to document and lend transparency into what I am working on for the infrastructure. Things are subject to change.

Currently the thinking is that there will be the main Django app in one container, Nginx in another, and Postgres in another. There is uWSGI, which is used to communicate between Nginx and Django - I am not sure how that fits into what container yet. 

Currently I am trying to make it so that for now at least there will be instructions to have a container hold the database at lease so people don't have to install PostgreSQL locally.