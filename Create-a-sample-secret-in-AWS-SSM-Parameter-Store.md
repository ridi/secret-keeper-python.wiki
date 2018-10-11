- From AWS console, go to Systems Manager > Parameter Store. Make sure you have selected the right region in which you created the encryption key.
- Click "Create Parameter".
- Enter Parameter details:
  - Name: `sample.secret`
  - Type: SecureString
  - KMS key source: My current account
  - KMS Key ID: Alias of the dedicated encryption key you created above, like `alias/ssm/secrets`. Or the key ID, like `11223344-5566-7788-9900-aabbccddeeff`.
  - Value: `pa$$w@rd!`
![Parameter Details](https://github.com/ridi/secret-keeper-python/blob/master/images/CreateParam-01-parameter-details.png)
- Click "Create Parameter"
