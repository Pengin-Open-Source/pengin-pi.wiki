- [Installation](#installation)
- [Environment](#environment)
- [Dependencies](#dependencies)
- [Configuration](#configuration)
- [Build Image](#build)

## Installation
### Decide which folder you want to install the pengin-pi:
`$ cd <your_path>`

NOTE: the next procedure will download the pengin-pi folder in your current directory.

### Clone the pengin-pi source:
`$ git clone https://github.com/Pengin-Open-Source/pengin-pi.git`

## Environment
### CD to your project directory:
`$ cd <your_path>/pengin-pi`

### Create the venv with Python version 3.11.1:
`$ python -m venv venv`

### Activate your source:
`$ source venv/bin/activate`

## Dependencies
### Install the dependencies:
`(venv)$ pip install -r requirements.txt`

NOTE: The pip version must belong to python 3.11.1.&nbsp; Check your version.

| Package Name | Description |
| ------------ | ----------- |
| Flask        | A web application framework. |
| Jinja2       | A web template framework designed to work with Python Flask and Django |
| Flask-SQLAlchemy | A Flask extension adding support for SQLAlchemy, the Python SQL toolkit. |
| Flask-Login | A Flask extension for user session management (e.g. for logging in, logging out). |
| WTForms     | A forms validation and rendering library. |
| Flask-WTF   | A Flask extension to help use the WTForms library. |
| email-validator | An email address syntax and deliverability validation library. |
| Flask-Principal | A framework for identity management. |
| Flask-Admin | An Flask extension for admin interfaces. |
| Flask-Commonmark | A Flask markdown language designed to easily plug in to a flask app and permit markdown language filters for markdown text. |
| Flask-Limiter | A Flask rate limit utility to set rates on routes and resources to prevent DDOS |
| pytz | Time zone conversion utilities |
| sqlalchemy | Python SQL toolkit |
| markupsafe | MarkupSafe implements a text object that escapes characters so it is safe to use in HTML and XML. |
| requests | HTTP requests library. |
| boto3 | AWS resource API for python |
| python-dotenv | Reads key-value pairs from a .env file and can set them as environment variables. |



## Configuration
### Get your API Keys and secrets and provide them in the .env file:
```
#S3
'S3_BUCKET' = "{{S3_BUCKET_NAME}}"
'S3_KEY' = "{{AWS_ACCESS_KEY}}"
'S3_SECRET' = "{{AWS_ACCESS_SECRET}}"
'S3_LOCATION' = 'http://{{BUCKET_NAME}}.s3.amazonaws.com/'

#SQL
'SQLALCHEMY_DATABASE_URI' = 'mysql://user:get_passwd@get_host/database'

#SES
'SES_SENDER' = 'get_email'
'SES_SENDER_NAME' = 'get_sender'
'SES_USERNAME_SMTP' = 'get_username'
'SES_PASSWORD_SMTP' = 'get_passswd'
'SES_HOST' = 'get_host'

#Domain
'URL' = '127.0.0.1:5000'

#Google Recaptcha
'SITE_KEY' = 'get_site_key' #google recaptcha
'SECRET_KEY' = 'get_secret_key' #google recaptcha
```
## Build
### Docker Build
`$ docker image build -t pengin-pi .`

NOTE: This assumes your working directory is in the project folder for pengin-pi

### Docker run
Two methods of running the container locally:

1. `$ docker run -p 5000:5000 -d pengin-pi:latest`
2. Run it in vscode:

![image](https://user-images.githubusercontent.com/58710710/213103482-8d9691c8-71b6-4362-b326-760557e1d559.png)


