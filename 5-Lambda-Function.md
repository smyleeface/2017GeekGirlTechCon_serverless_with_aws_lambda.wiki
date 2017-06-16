**[Create a lambda function](https://console.aws.amazon.com/lambda/home)**

1. Make sure you are in `us-west-2` region (Oregon).<br>
![choose_region](https://user-images.githubusercontent.com/8292341/27116839-45d640b4-5088-11e7-8cd0-e6f4df145d01.png)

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