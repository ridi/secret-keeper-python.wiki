- From AWS console, go to IAM > Policies.
- Click 'Create policy'.
- From "JSON" tab, paste following JSON text and replace `${YOUR_KEY_ID}` to the key ID that your created at [Create a dedicated encryption key in AWS KMS](https://github.com/ridi/secret-keeper-python/wiki/Create-a-dedicated-encryption-key-in-AWS-KMS).
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "VisualEditor0",
            "Effect": "Allow",
            "Action": [
                "kms:Decrypt",
                "ssm:GetParameter"
            ],
            "Resource": [
                "arn:aws:ssm:*:*:parameter/*",
                "arn:aws:kms:*:*:key/${YOUR_KEY_ID}"
            ]
        }
    ]
}
```
- Click "Review policy" and make sure that your policy summary looks like:
![Review Policy](https://github.com/ridi/secret-keeper-python/blob/dev/cli-support/images/CreatePolicy-01-review-policy.png)
- Name your policy as `SecretKeeperAccessPolicy`. 
- Click "Create policy".

