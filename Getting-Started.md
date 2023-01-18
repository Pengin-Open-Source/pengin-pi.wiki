- [Installation](#installation)
- [Environment](#environment)
- [Dependencies](#dependencies)
- [Configuration](#configuration)
- [Build Image](#build)
- [Deploy](#deploy)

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


## Deploy
### Lightsail
In this wiki, we currently only support Lightsail deployments.  The docker container should be able to deploy in any environment that can run docker containers.

### Install lightsailctl:
https://lightsail.aws.amazon.com/ls/docs/en_us/articles/amazon-lightsail-install-software

### Get container data:
`$ aws lightsail --region your-region --profile your-profile get-container-services`

### Push Docker Image
NOTE: This assumes your ~/.aws/credentials file has a [your-profile] entry with the correct credential for lightsail saved.

`$ aws lightsail push-container-image --region your-region --profile your-profile ---service-name your-service-name --image pengin-pi:latest --label pengin-pi-yourlabel`
Write down the final container image name.  It should be pengin-pi-yourlabel.X, where X is the latest number in the image list.

### Get container images
In the event you lost track of your image name:

`$ aws lightsail get-container-images --region your-region --profile your-profile --service-name your-service-name`

### Deploy the container
Complete the following steps to create deployment and public endpoint configuration JSON files, and then deploy your container image to your container service.

Create a new file, containers.json. Edit the file and add the following. Replace the X in :your-service-name.pengin-pi–yourlabel.X with the numeric value from the previous step. Save the file.

```
{
    "your-servicename": {
        "image": ":your-servicename.pengin-pi-yourlabel.X",
        "ports": {
            "5000": "HTTP"
        }
    }
}
```

The containers.json file describes the settings of the containers that will be launched on the container service. In this instance, the containers.json file describes the flask container, the image it will use and the port it will expose.
Create a new file, public-endpoint.json. Edit the file and add the following. Save the file.


```
{
    "containerName": "your-containername",
    "containerPort": 5000
}

```

The public-endpoint.json file describes the settings of the public endpoint for the container service. In this instance, the public-endpoint.json file indicates the flask container will expose port 5000. Public endpoint settings are only required for services that require public access.

After creating containers.json and public-endpoint.json files, your project directory should look like this:

![image](https://user-images.githubusercontent.com/58710710/213105438-717ce851-170a-422c-b5ed-2d1859791fb9.png)


Deploy the container to the container service with the AWS CLI using the [create-container-service-deployment](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/lightsail/create-container-service-deployment.html) command.

```
$ aws lightsail create-container-service-deployment --service-name your-servicename\
--containers file://containers.json\
--public-endpoint file://public-endpoint.json
```

Use the [get-container-services](https://awscli.amazonaws.com/v2/documentation/api/latest/reference/lightsail/get-container-services.html) command to monitor the state of the container until it changes to RUNNING.

`$ aws lightsail get-container-services --service-name your-servicename`