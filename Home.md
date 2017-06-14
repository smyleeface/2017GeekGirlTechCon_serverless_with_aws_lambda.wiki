Welcome to the serverless_with_aws_lambda_GeekGirlTechCon wiki!
1. [Create an IAM Policy for the Lambda function](https://console.aws.amazon.com/iam/home#/policies):
    1. create the policy `ggtc_aws_lambda_policy`
    
1. [Create IAM Role for Lambda function](https://console.aws.amazon.com/iam/home#/roles):
    1. role type: `AWS Lambda`
    1. apply the policy: `ggtc_aws_lambda_policy`
    1. create the role: `ggtc_aws_lambda_role`

1. [Create an SNS topic](https://console.aws.amazon.com/sns/v2/home):
    1. Make sure you are in `us-west-2` region (Oregon).
    2. Create topic: `ggtc_aws_lambda_topic`
    2. Subscribe to the topic with your phone number* and email**.
        - *text message rates apply
        - **you must confirm the subscription to receive email subsequent emails
    
1. [Create an S3 bucket](https://console.aws.amazon.com/s3/home):
    1. Create an s3 bucket with a unique name and select the `us-west-2` region (Oregon).
    Note: In this example I'm using `ggtc-aws-lambda-upload` as my bucket. You will need to create a unique name as bucket names are unique accross all AWS accounts.

4. [Create a lambda function](https:/console.aws.amazon.com/lambda/home)

    5. Make sure you are in `us-west-2` region (Oregon).
    5. Choose a blank function.
    5. Configure your triggers: 
    
        6. choose the S3 bucket created above
        7. Event type: `Object Created (All)`
        
    5. Name: `ggtc_aws_lambda_function`
    5. Runtime: `Python 2.7`
    5. Edit code inline: copy and paste the code from `lambda_function.py`
    5. In Environment variables put `TOPIC_NAME` as the key and `ggtc_aws_lambda_topic` as the value
    6. Enter the handler `lambda_function.lambda_handler`
    6. choose the role created earlier `ggtc_aws_lambda_role`
    7. expand the `advanced settings` tab and change the timeout to `10 seconds`.
    
2. Go to your S3 bucket and upload a file. Check your text and email!