Welcome to the serverless_with_aws_lambda_GeekGirlTechCon wiki!
1. [Create an IAM Policy for the Lambda function](https://console.aws.amazon.com/iam/home#/policies):
    1. create the policy: `ggtc_aws_lambda_policy`
    2. copy and paste the policy from `iam/ggtc_aws_lambda.json`
    ![iam_policy](https://user-images.githubusercontent.com/8292341/27116854-52a5d66a-5088-11e7-8fcd-a06500371dff.png)
    
1. [Create IAM Role for Lambda function](https://console.aws.amazon.com/iam/home#/roles):
    1. role type: `AWS Lambda`
    ![iam_create_role_1](https://user-images.githubusercontent.com/8292341/27116841-48e32fc4-5088-11e7-82ff-b007a3d56319.png)
   
    1. apply the policy: `ggtc_aws_lambda_policy`
    ![iam_create_role_2](https://user-images.githubusercontent.com/8292341/27116845-4cb2759c-5088-11e7-8e1e-702f8d5475da.png)
    
    1. create the role: `ggtc_aws_lambda_role`
    ![iam_create_role_3](https://user-images.githubusercontent.com/8292341/27116846-4cc12dc6-5088-11e7-9e90-945ade795a13.png)

1. [Create an SNS topic](https://console.aws.amazon.com/sns/v2/home):
    1. Make sure you are in `us-west-2` region (Oregon).
    ![choose_region](https://user-images.githubusercontent.com/8292341/27116839-45d640b4-5088-11e7-8cd0-e6f4df145d01.png)
    
    2. Create topic: `ggtc_aws_lambda_topic`
    ![sns_create_topic_1](https://user-images.githubusercontent.com/8292341/27116861-52cbfe6c-5088-11e7-8359-2c2ce116d99e.png)

    2. Subscribe to the topic with your phone number* or email**.
        - *text message rates apply
        ![sns_subscribe_sns](https://user-images.githubusercontent.com/8292341/27116862-52d361f2-5088-11e7-91a0-fce8f547c972.png)
        - **you must confirm the subscription to receive email
        ![sns_subscribe_email](https://user-images.githubusercontent.com/8292341/27116863-52d36d0a-5088-11e7-9325-4823a362b00a.png)
    
1. [Create an S3 bucket](https://console.aws.amazon.com/s3/home):
    1. Create an s3 bucket with a unique name and select the `us-west-2` region (Oregon).
    ![s3_create_bucket](https://user-images.githubusercontent.com/8292341/27116860-52c1baa6-5088-11e7-879a-d8d5c3b53d9d.png)
    Note: In this example I'm using `ggtc-aws-lambda-upload` as my bucket name. You will need to create a unique name as bucket names are unique accross all AWS accounts.

4. [Create a lambda function](https:/console.aws.amazon.com/lambda/home)

    5. Make sure you are in `us-west-2` region (Oregon).
    5. Choose a blank function.
    ![lambda_create_1](https://user-images.githubusercontent.com/8292341/27116853-52a1386c-5088-11e7-8006-e938761bc647.png)

    5. Configure your triggers: 
    
        6. choose the S3 bucket created above
        7. Event type: `Object Created (All)`
        ![lambda_create_2](https://user-images.githubusercontent.com/8292341/27116855-52b4a3ca-5088-11e7-9497-92d4561bdcd4.png)
        
    5. Name: `ggtc_aws_lambda_function`
    5. Runtime: `Python 2.7`
    ![lambda_create_3](https://user-images.githubusercontent.com/8292341/27116857-52bbbc0a-5088-11e7-8b37-571f7bea755d.png)

    5. edit code inline: copy and paste the code from `lambda_function.py`
    5. environment variables: `TOPIC_NAME` and `ggtc_aws_lambda_topic`
    ![lambda_create_4](https://user-images.githubusercontent.com/8292341/27116858-52bbff9e-5088-11e7-9b90-4fc867a4e563.png)

    6. enter the handler `lambda_function.lambda_handler`
    6. choose an existing role ()created earlier) `ggtc_aws_lambda_role`
    ![lambda_create_5](https://user-images.githubusercontent.com/8292341/27116856-52ba7c50-5088-11e7-98e0-32e5d9bea99a.png)

    7. expand the `advanced settings` tab and change the timeout to `10 seconds`.
    ![lambda_create_6](https://user-images.githubusercontent.com/8292341/27116859-52c13b62-5088-11e7-9698-14713b9cae95.png)
    
2. Go to your S3 bucket and upload a file

2. Receive a text
 
 
 and an email.