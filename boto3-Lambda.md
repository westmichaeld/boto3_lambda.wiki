# boto3_lambda
## What you'll need:
  - Python 3
  - Pip - Python package manager
  - AWS Lambda Account
  
## How to Setup an AWS Lambda Python Function

Our steps:
* Create a python virtual environment
* Setup AWS IAM and Lambda
* Setup AWS User Access Key Id and Secret Access Key to access AWS Lambda
* Create a new Lambda function using console
* How to create an AWS Lambda using Boto3
* How to launch an AWS Lambda Using Boto3
* How to access environment variables in AWS Lambda Python
* How to create zip file for AWS Lambda Python and update the code


### Create a python virtual environment
1.  Install python's virtualenv
    - In a terminal window navigate to your project directory
      ```
      cd ~/dev/boto3_lambda
      ```
    - Install virtualenv
      ```
      pip install virtualenv
      ```
    - Create a virtual environment
      ```
      virtualenv env
      ```
    - Activate the virtual environment
      ```
      source env/bin/activate
      ```
2.  With the virtualenv activated, we need to install the Python dependencies boto3 and dotenv
      - boto3 is the AWS SDK for Python
      - dotenv reads key-value pairs from a .env file and can set them as environment variables
    ```
    pip install boto3 python-dotenv
    ```
3.  Before we go further, in the same terminal session (your virtualenv) **verify** that boto3 and dotenv exist
    ```
    python
    >>> import boto3
    >>> boto3.__version__
    '1.18.46' <=== your version may be different
    >>> import dotenv
    >>> quit()
    ```

* 👍  Create a python virtual environment
* Setup AWS IAM and Lambda
* Setup AWS User Access Key Id and Secret Access Key to access AWS Lambda
* Create a new Lambda function using console
* How to create an AWS Lambda using Boto3
* How to launch an AWS Lambda Using Boto3
* How to access environment variables in AWS Lambda Python
* How to create zip file for AWS Lambda Python and update the code


### Setup AWS IAM and Lambda
With the virtualenv setup, we need a user with Lambda permissions.  This will allow python to interact with AWS.
Go to AWS IAM in your browser, click on Users then Add Users

![image](https://user-images.githubusercontent.com/11796644/154484699-ea8cae63-c1cd-411e-80bc-3fa7d1ac11ce.png)


![image](https://user-images.githubusercontent.com/11796644/154485745-77a4d745-b7ec-4b23-8dcc-20f7d2d912ba.png)

After adding a user name and selecting Access key - Programmatic access, scroll down and select Next: Permissions
Here we'll search Lambda and select AWSLambda_FullAccess

![image](https://user-images.githubusercontent.com/11796644/154487080-e2400bf9-125d-44a9-809a-809075dba08d.png)

Click Next: Tags  

Click Next: Review where you should see your user with permissions for AWS Lambda

![image](https://user-images.githubusercontent.com/11796644/154489576-cfa34f12-74bb-4a52-a71c-8df378a340f8.png)

Click Create User where our user will be created with a choice to either show your Access Key Id and Secret Access Key or Download to CSV.
The choice is up to you.  We'll need the Access Key Id and Secret Access for a python code.

![image](https://user-images.githubusercontent.com/11796644/154490884-2207ebf1-f6f4-4fe1-a0c6-af6148178f8f.png)

* 👍  Create a python virtual environment
* 👍  Setup AWS IAM and Lambda
* Setup AWS User Access Key Id and Secret Access Key to access AWS Lambda
* Create a new Lambda function using console
* How to create an AWS Lambda using Boto3
* How to launch an AWS Lambda Using Boto3
* How to access environment variables in AWS Lambda Python
* How to create zip file for AWS Lambda Python and update the code

### Setup AWS User Access Key Id and Secret Access Key to access AWS Lambda

We now have an AWS user that has access to Lambda.  We also have our Access Key Id and Secret Access Key.
Let's go back to our Python Virtualenv session.  Here in the root project directory, create a file named .env add your
* Access Key Id 
* Secret Access Key
* Region

Your .env file should look like this:

```
AWS_LAMBDA_ACCESS_KEY=AKIAQXXXXXXXXXFV6YYY
AWS_LAMBDA_SECRET_KEY=faaaabhjhjhdsjhdsjhdssU1
AWS_REGION=us-east-1
```

Save and close the .env file. 
Next create a file.  You can name it anything you like, I'm naming it start_boto3_session.py.  Below is the code.  This files will read the .env and create a AWS session object.

start_boto3_session.py
```
import os
import boto3
from dotenv import load_dotenv

def get_aws_keys():
    load_dotenv()
    return os.getenv('AWS_LAMBDA_ACCESS_KEY'), os.getenv('AWS_LAMBDA_SECRET_KEY')

def init_aws_session():
    access_key, secret_key = get_aws_keys()
    return boto3.Session(aws_access_key_id=access_key, aws_secret_access_key=secret_key, region_name=os.getenv('AWS_REGION'))
```

Save and close the file.

* 👍  Create a python virtual environment
* 👍  Setup AWS IAM and Lambda
* 👍  Setup AWS User Access Key Id and Secret Access Key to access AWS Lambda
* Create a new Lambda function using console
* How to create an AWS Lambda using Boto3
* How to launch an AWS Lambda Using Boto3
* How to access environment variables in AWS Lambda Python
* How to create zip file for AWS Lambda Python and update the code

### Create a new Lambda function using AWS Console

Go to AWS Lambda and create New Lambda Function.
Selecting Author from scratch.
Name the function
Select a Python version
Click Create Function


![image](https://user-images.githubusercontent.com/11796644/154519726-60d02cc3-2492-461f-af3c-e694cf27c0b1.png)

Now we have 

* 👍  Create a python virtual environment
* 👍  Setup AWS IAM and Lambda
* 👍  Setup AWS User Access Key Id and Secret Access Key to access AWS Lambda
* 👍  Create a new Lambda function using console
* How to create an AWS Lambda using Boto3
* How to launch an AWS Lambda Using Boto3
* How to access environment variables in AWS Lambda Python
* How to create zip file for AWS Lambda Python and update the code

### How to create an AWS Lambda using Boto3 

In AWS Lambda , we should still see:

![image](https://user-images.githubusercontent.com/11796644/154527144-c7960774-c731-477e-b5af-cbc44c429444.png)


Click on Test.  Ensure that New Event is selected. Template can be anything you want. Provide a test name
In the editor, edit the json to read:
{
    "first_name" : "boto3",
    "last_name"  : "lambda"
}

Click the Code tab

![image](https://user-images.githubusercontent.com/11796644/154542905-a1b38407-484b-4f11-b26b-7a2cb03b9652.png)

Replace the code with:
```
import json

def lambda_handler(event, context):
    first_name = event['first_name']
    last_name = event['last_name']
    
    return{
         'statusCode' : 200,
         'body' : json.dumps('Hello %s %s'%(first_name, last_name))
}
```

* File/Save
* Click the dropdown arrow, and we should see our test event
* Click Deploy
* Click Test

Additionally, over in the python virtualenv session
Create a python file, named test_lambda.py
```
import os
import json

def lambda_handler(event, context):
    first_name = event['first_name']
    last_name = event['last_name']
    country = os.environ['COUNTRY']
    
    return{
         'statusCode' : 200,
         'body' : json.dumps('Hello %s %s and you are from %s'%(first_name, last_name, country))
}
```
Now we have 

* 👍  Create a python virtual environment
* 👍  Setup AWS IAM and Lambda
* 👍  Setup AWS User Access Key Id and Secret Access Key to access AWS Lambda
* 👍  Create a new Lambda function using console
* 👍  How to create an AWS Lambda using Boto3
* How to launch an AWS Lambda Using Boto3
* How to access environment variables in AWS Lambda Python
* How to create zip file for AWS Lambda Python and update the code

### How to launch an AWS Lambda using Boto3

In our python virtualenv session
Create a python file, I'm going to name it get_full_name.py
*** NOTE: The file name and function name lambda_handler

get_full_name.py
```
import start_boto3_session

session = start_boto3_session.init_aws_session()
lambda_client = session.client('lambda')

lambda_payload = '{"first_name" : "boto3", "last_name" : "lambda"}'

res = lambda_client.invoke(FunctionName='westy_python_lambda_func', InvocationType='RequestResponse', Payload=lambda_payload)

print('Lambda return: ', end='')
while True:
   try:
       content = res['Payload'].next()
       print(content)
   except StopIteration:
       break
```

Now we can execute get_full_name.py
```
python ./get_full_name.py
Lambda return: b'{"statusCode": 200, "body": "\\"Hello boto3 lambda\\""}'
```

Now we have 

* 👍  Create a python virtual environment
* 👍  Setup AWS IAM and Lambda
* 👍  Setup AWS User Access Key Id and Secret Access Key to access AWS Lambda
* 👍  Create a new Lambda function using console
* 👍  How to create an AWS Lambda using Boto3
* 👍  How to launch an AWS Lambda Using Boto3
* How to access environment variables in AWS Lambda Python
* How to create zip file for AWS Lambda Python and update the code

### How to access environment variables in AWS Lambda Python
Alternatively environmental variables can be set within AWS Lambda's Configuration Tab
Go to AWS Lambda, click on your function.
In the Configuration tab, click on Environmental variables in the left side bar.

![image](https://user-images.githubusercontent.com/11796644/154560868-b8030dfa-ec64-4794-9f1c-3eda3d2d3ca5.png)

Click Edit to add a variable

![image](https://user-images.githubusercontent.com/11796644/154561287-eac72ad1-f507-4f07-a660-030fe7c332fd.png)

Next Click the Code Tab and modify the python file to read:

![image](https://user-images.githubusercontent.com/11796644/154714104-c6cb42e8-9959-4f8c-92a7-18e2570b3fab.png)

* 👍  Create a python virtual environment
* 👍  Setup AWS IAM and Lambda
* 👍  Setup AWS User Access Key Id and Secret Access Key to access AWS Lambda
* 👍  Create a new Lambda function using console
* 👍  How to create an AWS Lambda using Boto3
* 👍  How to launch an AWS Lambda Using Boto3
* 👍 How to access environment variables in AWS Lambda Python
* How to create zip file for AWS Lambda Python and update the code

### How to create zip file for AWS Lambda Python and update the code
 This final step is how to create a zip file for our Python virtualenv and update the code in AWS Lambda.  This enables us to update our code then send it to AWS Lambda.

First, we'll need to run aws configure to load our keys into the virtualenv session.  We'll need the keys we set aside in Setup AWS User Access Key Id and Secret Access Key to access AWS Lambda.

```
aws configure
AWS Access Key ID [None]: YOURACCESSKEY
AWS Secret Access Key [None]: YOURSECRETKEY
Default region name [us-east-1]: us-east-1
Default output format [None]:
```

Next we will zip our get_full_name.py file 
```
zip test_lambda.zip test_lambda.py
```

Then we will update our lambda function.  This says Hey Lambda, I am update your function named westy_python_lambda 
with the contents of test_lambda.zip
```
aws lambda update-function-code --function-name westy_python_lambda_func --zip-file fileb://test_lambda.zip
```
Next we need to update the function configuration.  This says Hey Lambda, I am update the configuration of your function
```
aws lambda update-function-configuration --function-name westy_python_lambda_func --handler test_lambda.lambda_handler
```

To simplify, create a MakeFile
```
upload:
	echo "Preparing zip file for upload..."
        zip test_lambda.zip test_lambda.py
        echo "Updating Lambda code"
	aws lambda update-function-code --function-name westy_python_lambda_func -zip-file fileb://test_lambda.zip
        aws lambda update-function-configuration --function-name westy_python_lambda_fun --handler test_lambda.lambda_handler
run:
	python ./invoke_lambda.py
```

* 👍  Create a python virtual environment
* 👍  Setup AWS IAM and Lambda
* 👍  Setup AWS User Access Key Id and Secret Access Key to access AWS Lambda
* 👍  Create a new Lambda function using console
* 👍  How to create an AWS Lambda using Boto3
* 👍  How to launch an AWS Lambda Using Boto3
* 👍  How to access environment variables in AWS Lambda Python
* 👍  How to create zip file for AWS Lambda Python and update the code




 




Reference
https://unbiased-coder.com/aws-lambda-python-function/#How_to_setup_the_environment_for_an_AWS_Lambda_Python_function




