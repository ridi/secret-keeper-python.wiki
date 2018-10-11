- From AWS console, go to IAM > Encryption Keys.
- Select your region and click "Create key".
- From "Step 1", enter alias for your encryption key (`ssm/secrets` in this example) and click "Next step".
![Key Alias](https://github.com/ridi/secret-keeper-python/blob/master/images/CreateKey-01-alias.png)
- Skip and click "Next step" for "Step 2: Add Tags" and "Step 3: Define Key Administrative Permissions".
- From "Step 4: Define Key Usage Permissions", find the dedicated user that you created above (`secret-keeper-user` in this example) and check on it. Click "Next step".
![Key Usage Permissions](https://github.com/ridi/secret-keeper-python/blob/master/images/CreateKey-02-usage-permissions.png)
- Review your key policy and click "Finish".
- Confirm that a encryption key is created in your region.
![Success](https://github.com/ridi/secret-keeper-python/blob/master/images/CreateKey-03-success.png)