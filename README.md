# GitHub Actions OIDC with AWS CloudFormation

This example uses GitHub Actions OIDC to upload `index.html` to a private S3
bucket without storing long-lived AWS credentials in GitHub.

## Setup

1. Deploy the stack in `eu-west-1` using AWS credentials authorized to create
   IAM and S3 resources:

   ```sh
   aws cloudformation deploy \
     --template-file cloudformation/oidc-template.yml \
     --stack-name github-oidc-demo \
     --region eu-west-1 \
     --capabilities CAPABILITY_IAM \
     --parameter-overrides GitHubRepository=OWNER/REPO GitHubEnvironment=dev
   ```

   Alternatively, install the [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html)
   and deploy the same template with:

   ```sh
   sam deploy \
     --template-file cloudformation/oidc-template.yml \
     --stack-name github-oidc-demo \
     --region eu-west-1 \
     --capabilities CAPABILITY_IAM \
     --resolve-s3 \
     --parameter-overrides GitHubRepository=OWNER/REPO GitHubEnvironment=dev
   ```

   SAM may create a separate managed S3 bucket for deployment artifacts.

   Run this command again to update an existing stack.

   Replace `OWNER/REPO` with the repository that will run the workflow.
   For repositories using immutable OIDC subject
   claims, use `OWNER@OWNER_ID/REPO@REPO_ID` instead. See GitHub's
   [OIDC documentation](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
   for subject formats. The template creates the GitHub OIDC provider; an
   account with that provider already configured must reuse it instead of
   creating a duplicate.

2. Obtain the stack outputs:

   ```sh
   aws cloudformation describe-stacks --stack-name github-oidc-demo \
     --region eu-west-1 --query 'Stacks[0].Outputs' --output table
   ```

3. In the GitHub repository's `dev` environment, set the Actions variables
   `AWS_ROLE_ARN` to the `RoleArn` output and `S3_BUCKET` to the `BucketName`
   output. Configure the environment's deployment branch rules to allow only
   the intended branch, such as `main`.

4. Commit and push the files, then run **Get Caller Identity** from the Actions
   tab, selecting the allowed branch. If `AWS_ROLE_ARN` is not configured, enter
   the stack's `RoleArn` output in the optional `aws_role_arn` input instead.
   The input takes precedence over the variable. Run **Deploy Site** to upload
   the example; it requires the environment variables configured in step 3.

The IAM trust policy authorizes the `dev` environment rather than a specific
branch. Without environment deployment branch rules, other branches that can
use that environment can also assume the role. If you change the environment
name, update both the stack parameter and the workflow job environments.

The bucket remains private; this example uploads an object but does not publish
an S3 website.

## Cleanup

Delete the stack when it is no longer needed:

```sh
aws cloudformation delete-stack --stack-name github-oidc-demo --region eu-west-1
```

Alternatively, if using SAM:

```sh
sam delete --stack-name github-oidc-demo --region eu-west-1
```

This also deletes the stack's OIDC provider, so check that no other roles depend
on it. The current template retains the site bucket; empty and delete it
separately when it is no longer needed. SAM's managed deployment bucket, if
created, is separate from the site bucket.
