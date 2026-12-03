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

- Progress (Basic / Implementation / Advanced 1 / Advanced 2)
- Work performed
- Basic results (operation, access, architecture and monthly estimate)
- Where you used AI and what you verified yourself
- Observations and questions

### Implementation

- Change and reason
- Plan differences (final line and changed resources)
- Before/after results for the same question
- Rollback procedure and result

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

<!-- Complete and push when done with AWS. If continuing beyond the deadline, record the planned cleanup date and update this section afterward. -->

- Cleanup status (done / scheduled, with date)
- Final `terraform destroy` line
- Final state bucket deletion line (redact the account ID)
