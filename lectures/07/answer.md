# Lecture 07 answers

## Exercise

<!-- Leave unfinished steps blank. Omit account IDs, emails, tokens, passwords and public app URLs. The STS ARN includes your email. Copy plan excerpts using the redacted command from STEP 3 item 5. -->

### STEP 3 — Terraform plan

- STEP 3 final plan line:
Plan: 36 to add, 0 to change, 0 to destroy.

STEP 3 block from # aws_lambda_function.chat will be created through the closing brace:
# aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "REDACTED"
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }

STEP 4 final apply line:
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

STEP 4 cloudfront_distribution_id:
<REDACTED>


STEP 5 unauthenticated API result:
HTTP/2 401
{"message":"Unauthorized"}

STEP 5 Lambda logs:
Using model: us.amazon.nova-lite-v1:0

Bedrock response usage:
inputTokens: 5
outputTokens: 346
totalTokens: 351

REPORT:
Duration: 7091.56 ms
Billed Duration: 7440 ms
Memory Size: 128 MB
Max Memory Used: 92 MB
Init Duration: 347.93 ms

Observations and questions:

    The Terraform plan showed 36 resources to be added, with no changes or destructions.
    The Lambda function was configured with the python3.14 runtime.
    The Lambda function used the model us.amazon.nova-lite-v1:0.
    The Lambda timeout was 30 seconds and the configured memory was 128 MB.
    The deployment completed successfully with 36 resources added.
    The CloudFront application loaded successfully.
    Sign-in was completed using the invited course account.
    A signed-in browser request returned an answer.
    An unauthenticated API request returned HTTP 401 Unauthorized.
    API Gateway rejected the unauthenticated request before Lambda execution.
    The Lambda logs confirmed model usage, Bedrock token usage, execution time, and memory usage.
    Account IDs, email addresses, passwords, tokens, public application URLs, and other private deployment identifiers were omitted.

## Homework

<!-- Proceed in order and submit what you complete. -->

- Progress: Basic and Implementation completed. Advanced 1 and Advanced 2 not started.
- Work performed:
  - Completed the Basic deployment and verification.
  - Changed the Lambda model from Amazon Nova Lite to Amazon Nova Micro.
  - Reviewed the Terraform plan.
  - Redeployed the Lambda function.
  - Asked the same question before and after the change.
  - Compared the answers and Lambda logs.
- Basic results:
  - Operation: Terraform deployed the SimpleChat application successfully.
  - Apply result: `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
  - Access: The permitted user could sign in through the web application and receive an answer.
  - Unauthenticated API access: A direct API request without an authentication token returned HTTP 401 Unauthorized.
  - Architecture:
    - CloudFront served the web application.
    - Cognito handled user authentication.
    - API Gateway protected the chat API.
    - Lambda processed authenticated requests.
    - Amazon Bedrock generated the answer.
    - CloudWatch Logs recorded model usage, token counts, duration, and memory usage.
  - Basic model: `us.amazon.nova-lite-v1:0`
  - Basic example log:
    - Input tokens: 5
    - Output tokens: 346
    - Total tokens: 351
    - Lambda duration: approximately 7092 ms
    - Configured memory: 128 MB
    - Maximum memory used: 92 MB
  - Monthly estimate:
    - Assumed usage: 100 users × 10 questions per day × 20 days = 20,000 calls per month.
    - The estimate should be calculated using the Bedrock input-token and output-token rates for `us.amazon.nova-lite-v1:0`.
    - Lambda, API Gateway, CloudFront, S3, and CloudWatch Logs may add additional charges.
    - The estimate is before free-tier discounts. I did not include account-specific free-tier adjustments.
  - The public application URL, AWS account ID, email address, Cognito identifiers, bucket name, passwords, and tokens were omitted.

- Where I used AI and what I verified myself:
  - AI assistance was used to interpret Git, Terraform, AWS CLI, API, and CloudWatch output.
  - AI assistance was used to help troubleshoot the Codespace terminal, Git LFS, AWS SSO setup, and deployment workflow.
  - I personally verified the Terraform plan and apply results.
  - I personally signed in to the deployed application.
  - I personally asked the test question before and after the model change.
  - I personally verified the HTTP 401 response from the unauthenticated API request.
  - I personally checked the Lambda logs.

- Observations and questions:
  - The unauthenticated API request was rejected with HTTP 401 before Lambda execution.
  - The signed-in browser request reached Lambda and Bedrock successfully.
  - The two Nova models produced similar answers with different wording.
  - The Nova Micro test used more tokens and had a slightly longer Lambda duration in this comparison.
  - Lambda memory usage remained 92 MB maximum with 128 MB configured memory.
  - Advanced 1 and Advanced 2 were not completed.

### Implementation

- Change and reason:
  - Changed the model from `us.amazon.nova-lite-v1:0` to `us.amazon.nova-micro-v1:0`.
  - The reason was to compare two supported Amazon Nova models using the same question.

- Plan differences:
  - The Terraform plan changed the model output from Nova Lite to Nova Micro.
  - No unexpected resource replacement or destruction was observed.
  - The relevant plan difference was:

Changes to Outputs:
  ~ model_id = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"

    Changed resource:
        aws_lambda_function.chat
        The Lambda environment variable MODEL_ID changed to us.amazon.nova-micro-v1:0.

    Final apply line: Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

    Before/after question: Explain cloud computing in two sentences.

    Before result using Nova Lite:
        An answer was returned.
        The answer described cloud computing as the delivery of computing services over the Internet and mentioned pay-as-you-go pricing.
        Model: us.amazon.nova-lite-v1:0
        Input tokens: 362
        Output tokens: 64
        Total tokens: 426
        Duration: 4783.57 ms
        Billed duration: 5137 ms
        Memory size: 128 MB
        Maximum memory used: 92 MB

    After result using Nova Micro:
        An answer was returned.
        The answer described cloud computing as Internet-based, pay-as-you-go computing services and mentioned scalability and reduced infrastructure management.
        Model: us.amazon.nova-micro-v1:0
        Input tokens: 437
        Output tokens: 86
        Total tokens: 523
        Duration: 5348.68 ms
        Billed duration: 5633 ms
        Memory size: 128 MB
        Maximum memory used: 92 MB

    Comparison:
        Both models successfully answered the same question.
        The answers were similar in meaning but used different wording.
        Nova Micro used more tokens in this test.
        Nova Micro also had a slightly longer execution time in this test.
        Maximum memory usage was the same for both tests.

    Rollback procedure and result:
        The implementation change was rolled back by restoring the model setting to:
        us.amazon.nova-lite-v1:0

    A restoration plan was reviewed before applying it.
    Restoration apply result:
Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

    After restoration, a browser request was tested.
    The Lambda logs were checked after a browser request using the restored Nova Lite configuration.
    Using model: us.amazon.nova-lite-v1:0

    Restoration status: Completed successfully. The browser returned an answer and the Lambda logs confirmed that Nova Lite was being used.


### Advanced 1

- Provider and model
- API details (authentication and request/response format)
- How the API key was provided (omit the key)
- Observed failure and evidence for its cause and fix
- Results (for example Lambda logs)
- Restoration before Advanced 2 (final plan line and `Using model:`)

### Advanced 2

<!-- Redact IDs and emails. Use the redacted STEP 3 command for plan excerpts. -->

- 2-1 criteria set before Green
- 2-1 Green change
- 2-1 final plan lines for alias, canary, switch and rollback
- 2-1 canary counts by version and observed differences
- 2-1 switch or rollback decision and reason
- 2-1 rollback time
- 2-1 drift after changing the alias outside Terraform and how you reconciled it
- 2-2 AI used and prompt
- 2-2 deployment report and decision
- 2-2 canary report and decision
- 2-2 switch report and decision
- 2-2 AI mistakes or rule violations and differences from 2-1

## Cleanup

- Cleanup status: done.
- Terraform state reported no managed resources.
- State bucket deletion: completed successfully; bucket name and account ID omitted.
- The application resources were destroyed before the state bucket was deleted.
- Advanced 1 was not completed, so no Gemini secret was created.
