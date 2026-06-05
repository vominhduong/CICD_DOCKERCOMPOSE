<p align="center">
    <img src="dockerized_logo.png" alt="logo" width="800px">
</p>
<p align="center">
    Dockerized web app template using NGINX, Flask, and PostgreSQL.
</p>
<p align="center">
    <a href="https://travis-ci.org/Radu-Raicea/Dockerized-Flask"><img src="https://travis-ci.org/Radu-Raicea/Dockerized-Flask.svg?branch=master" alt="Travis" /></a>
</p>


    .
    ├── LICENSE
    ├── README.md
    ├── docker-compose.yml
    ├── dockerized_logo.png
    ├── flask
    │   ├── Dockerfile
    │   ├── config.py
    │   ├── manage.py
    │   ├── project
    │   │   ├── __init__.py
    │   │   ├── controllers
    │   │   │   ├── __init__.py
    │   │   │   └── routes.py
    │   │   ├── models
    │   │   │   ├── __init__.py
    │   │   │   └── names.py
    │   │   ├── static
    │   │   │   ├── css
    │   │   │   ├── img
    │   │   │   └── js
    │   │   └── templates
    │   │       └── index.html
    │   ├── requirements.txt
    │   └── tests
    │       ├── __init__.py
    │       ├── test_configs.py
    │       └── test_website.py
    ├── nginx
    │   ├── Dockerfile
    │   ├── app.conf
    │   └── nginx.conf
    └── postgres
        ├── Dockerfile
        └── create.sql


---

