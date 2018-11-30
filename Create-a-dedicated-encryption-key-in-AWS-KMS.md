- From AWS console, go to IAM > Encryption Keys.
- Select your region and click "Create key".
- From "Step 1", enter alias for your encryption key (`ssm/secrets` in this example) and click "Next step".
![Key Alias](https://github.com/ridi/secret-keeper-python/blob/master/images/CreateKey-01-alias.png)
- Skip and click "Next step" for "Step 2: Add Tags", "Step 3: Define Key Administrative Permissions", and "Step 4: Define Key Usage Permissions".
- Review your key policy and click "Finish".
![Review Key](https://github.com/ridi/secret-keeper-python/blob/dev/cli-support/images/CreateKey-02-review.png)
- Confirm that a encryption key is created in your region.
![Success](https://github.com/ridi/secret-keeper-python/blob/master/images/CreateKey-03-success.png)
- **Copy the key ID**, since you will be using it in the next step.