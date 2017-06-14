[Create an S3 bucket](https://console.aws.amazon.com/s3/home):

1. Create an s3 bucket with a unique name and select the `us-west-2` region (Oregon).
>Note: In this example I'm using `ggtc-aws-lambda-upload` as my bucket name. You will need to create a unique name as bucket names are unique across all AWS accounts.

![s3_create_bucket](https://user-images.githubusercontent.com/8292341/27116860-52c1baa6-5088-11e7-879a-d8d5c3b53d9d.png)

2. copy the bucket policy from `s3_bucket/bucket_policy` replacing `PUT-YOUR-BUCKET-NAME-HERE` with your bucket name.
2. paste the policy in the `Permissions > Bucket Policy` tab in S3.
![s3_bucket_policy](https://user-images.githubusercontent.com/8292341/27117898-915287dc-508d-11e7-97b4-b3b3548e6d9e.png)
