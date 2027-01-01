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
     --parameter-overrides GitHubRepository=OWNER/REPO GitHubBranch=main
   ```

   Replace `OWNER/REPO` and, if necessary, `main` with the repository and branch
   that will run the workflow. For repositories using immutable OIDC subject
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

3. In the GitHub repository's Actions variables, set `AWS_ROLE_ARN` to the
   `RoleArn` output and `S3_BUCKET` to the `BucketName` output.

4. Commit and push the files, then run **Deploy Site** from the Actions tab,
   selecting the configured branch. Only that branch is trusted by the role.

The bucket remains private; this example uploads an object but does not publish
an S3 website. CloudFormation retains the bucket when the stack is deleted, so
remove its contents and delete it separately when it is no longer needed.
