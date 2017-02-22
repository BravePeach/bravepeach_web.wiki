# Welcome to the BravePeach's Web wiki!

## Server Architecture

[[https://github.com/BravePeach/bravepeach_web/blob/master/cloudcraft - BravePeach.png]]

## Dev. Info

### System Requisites
- Up-to-date System (`sudo apt update && sudo apt upgrade`)
- git (`sudo apt install git`)
- ssh (`sudo apt install ssh`)
- pip (`sudo apt install python3-pip`)
- virtualenv (`sudo pip3 install virtualenv`)

### Environment
- [Ubuntu 16.04 LTS x64](https://www.ubuntu.com/) on [AWS](https://aws.amazon.com/ko/)
- [Python 3.5](https://www.python.org/)
- [MySQL 5.7](https://www.mysql.com/)
- [Pycharm](https://www.jetbrains.com/pycharm/) (Recommended)

### Stack
- [Django 1.10](https://www.djangoproject.com/)
- [Nginx](https://www.nginx.com/)
- [Celery](http://www.celeryproject.org/)

### Setting
```bash
$ virtualenv [venv_name]
$ . .[venv_name]/bin/activate
([venv_name])$ pip install -r requirements.txt
