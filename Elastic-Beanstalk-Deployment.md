To deploy into Elastic beanstalk

# EB Deployment

* On first Run  ``eb create --tags owner=YOUR_EMAIL``
* Create RDS database (Postgres)
* Edit RDS database security group to include itself as a inbound connection for postgres (see http://docs.aws.amazon.com/elasticbeanstalk/latest/dg/AWSHowTo.RDS.html for more details)
* Copy the portal\aws_local_settings_template.py and fill in your details - upload it to root of an S3 Bucket as local_settings.py
* Ensure Elastic Beanstalk has access to the bucket
    * This is done via the IAM Role for the EB cluster - it is recommended to create an role for each environment to avoid leaking configuration information
* Run ``eb setenv CONFIG_BUCKET=YOUR_BUCKET_NAME SUPER_USER_NAME='YOUR_USERNAME' SUPER_USER_PASSWORD='YOUR_PASSWORD' SUPER_USER_EMAIL="YOUR_EMAIL"``
* Subsequently run ``eb deploy``
* Edit instances and add RDS security group to instances

# Static Files from S3
This is an optimisation - by default EB serves static files from the instance. You can also move them to S3 by configuring DJANGO-Storages

* Create a S3 bucket to hold the static content
* Make it publicly accessible
* Create an IAM user that can manage the bucket (put/get/list)
* Add details to local_settings file



## To run manage.py interactively
```
eb ssh
source /opt/python/run/venv/bin/activate
cd /opt/python/current/app
```