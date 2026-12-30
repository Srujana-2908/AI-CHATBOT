# InfraBot — AI-Powered AWS Infrastructure Automation

InfraBot is a proof of concept (POC) that allows users to create AWS infrastructure using natural language prompts. It uses Amazon Bedrock to generate AWS CloudFormation YAML, provides a preview for user approval, and provisions the approved resources in the requested AWS environment and region.

Users can enter their requirements by typing or speaking. Voice input is converted into editable text in real time using Amazon Transcribe Streaming.

> **Project status:** Proof of concept. This project is not yet production-ready. The README describes the documented implementation as of December 2026.

## Objective

Reduce the manual effort involved in AWS infrastructure provisioning by combining Generative AI, Infrastructure as Code (IaC) and automated deployment workflows.

- Convert natural language requirements into CloudFormation YAML.
- Provision single resources, multiple resources and integrations between AWS services.
- Allow users to review and approve the generated template before deployment.
- Track deployment progress and display resource creation failures.
- Support hands-free prompt entry using AI-powered speech recognition.

## Key features

| Feature | Description |
| --- | --- |
| Natural language input | Describe infrastructure requirements using plain English. |
| Voice-to-text input | Convert microphone audio into editable text using Amazon Transcribe Streaming. |
| Custom AWS vocabulary | Improve recognition of terms such as S3, SNS, SQS, Lambda and CloudFormation. |
| AI-generated YAML | Generate CloudFormation templates using Amazon Bedrock. |
| YAML preview and approval | Review the generated template before deploying; rejected templates are not deployed. |
| Multi-resource provisioning | Create multiple services and configure dependencies and integrations in one stack. |
| Environment and region selection | Use the requested environment and region, with a configured default region if omitted. |
| Stack tracking | Generate a unique Stateful ID for each prompt and retrieve deployment status using that ID. |
| Error reporting | Display CloudFormation deployment errors in the user interface. |
| Enhanced prompt composer | Expanding text area, file selection, microphone and Send controls. |

**Attachment support:** The plus button currently supports local selection and removal of up to five files, each up to 10 MB. File contents are not uploaded or sent to Bedrock. AI prompt refinement is also not implemented.

## Architecture

```mermaid
flowchart TD
    UI["InfraBot UI on S3 and CloudFront"]
    API["Amazon API Gateway"]
    SIGN["Speech-to-Text Lambda"]
    STT["Amazon Transcribe Streaming"]
    GEN["JSON Conversion Lambda"]
    AI["Amazon Bedrock"]
    REVIEW["CloudFormation YAML preview"]
    APPROVE{"User approves?"}
    SF["AWS Step Functions"]
    CREATE["Stack Creation Lambda"]
    CFN["AWS CloudFormation"]
    AWS["AWS resources and integrations"]
    STATUS["CheckStackStatus / Stack Status Updater"]
    DB[("Aurora Serverless")]
    GET["Get Status Lambda"]
    STOP["No deployment"]

    UI -->|Voice session request| API
    API -->|Speech route| SIGN
    SIGN -->|Signed WebSocket URL| UI
    UI -->|Microphone audio| STT
    STT -->|Live transcript| UI
    UI -->|Submit text prompt| API
    API -->|Preview request| GEN
    GEN --> AI
    AI -->|Generated YAML| GEN
    GEN -->|YAML and Stateful ID| REVIEW
    REVIEW --> APPROVE
    APPROVE -->|No| STOP
    APPROVE -->|Yes - deploy request| API
    API -->|Deploy| GEN
    GEN --> SF
    SF --> CREATE
    CREATE --> CFN
    CFN --> AWS
    SF --> STATUS
    CFN -->|Stack status and errors| STATUS
    STATUS -->|Final status| DB
    UI -->|Fetch stack by ID| API
    API -->|Status request| GET
    GET --> DB
    GET -->|Status and error details| UI
```

## Technologies used

| Category | Technology |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Hosting | Amazon S3, Amazon CloudFront |
| API management | Amazon API Gateway |
| Backend | AWS Lambda, Python, boto3, Botocore |
| Generative AI | Amazon Bedrock |
| Speech recognition | Amazon Transcribe Streaming, custom vocabulary |
| Audio and real-time communication | Web Audio API, WebSocket |
| Infrastructure as Code | AWS CloudFormation, YAML |
| Workflow orchestration | AWS Step Functions |
| Database | Amazon Aurora Serverless, RDS Data API, SQL |
| Configuration and secrets | AWS Systems Manager Parameter Store, AWS Secrets Manager |
| Monitoring and permissions | Amazon CloudWatch, AWS IAM |

The implementation uses CloudFormation directly. CodeBuild, Terraform and AWS CDK are not part of this documented workflow.

## End-to-end workflow

1. The user enters a prompt in the UI, specifying the desired AWS resources and, optionally, the environment and region.
2. For voice input, Amazon Transcribe converts speech into text. The user can review and edit the transcript.
3. The user submits the prompt through API Gateway.
4. The JSON Conversion Lambda sends the prompt to Amazon Bedrock, which generates CloudFormation YAML.
5. The UI displays the YAML for review and receives a unique Stateful ID.
6. The user approves or rejects the template. Deployment is initiated only after approval.
7. AWS Step Functions invokes the Stack Creation Lambda to create the CloudFormation stack.
8. CloudFormation provisions the resources and their integrations in the target environment and region.
9. The workflow waits, checks the stack status and updates the Aurora database when a terminal outcome is reached.
10. The user selects **Fetch Stack by ID** and enters the Stateful ID to view the deployment result or error details.

### Step Functions deployment workflow

```text
CreateStack
    |
WaitAndCheckStatus <---+
    |                  |
CheckStackStatus       |
    |                  |
IsStackTerminal?       |
    | No --------------+
    | Yes
UpdateDB
```

The state machine is documented as `infra_statemachine`. A successful state machine execution does not necessarily mean that CloudFormation successfully created the resources; the final stack status must also be checked.

## Lambda functions

| Function | Responsibility |
| --- | --- |
| `json_conversion_lambda` | Processes preview and deployment requests. Calls Bedrock to generate YAML, returns the Stateful ID and initiates the deployment workflow after approval. |
| `stack_creation_lambda` | Receives the approved YAML, environment and region through Step Functions and initiates CloudFormation stack creation. |
| `stack_status_updater_lambda` | Checks CloudFormation stack status and records the final outcome and error details in Aurora. |
| `get_status_lambda` | Retrieves deployment information from Aurora using the Stateful ID and returns the result to the UI. |
| `speech_to_text_lambda` | Generates a short-lived signed WebSocket URL for Amazon Transcribe so that the browser can stream audio and receive transcripts directly. |

## Voice-to-text integration

The microphone feature is integrated into the existing prompt composer without replacing the YAML generation or deployment logic.

1. The user clicks the microphone button and grants browser microphone permission.
2. The browser requests a signed WebSocket URL through API Gateway and the Speech-to-Text Lambda.
3. The Lambda signs the URL using its temporary execution-role credentials and Botocore SigV4QueryAuth.
4. The browser streams 16 kHz PCM audio directly to Amazon Transcribe Streaming.
5. Transcribe returns live results, which populate the prompt field.
6. The user stops recording, reviews the transcription and submits the prompt.

### Transcribe configuration

| Setting | Documented value |
| --- | --- |
| AWS region | `eu-central-1` |
| Language | `en-IN` (English — India) |
| Custom vocabulary | `infrabot-aws-vocabulary` |
| Audio encoding | PCM |
| Sample rate | 16,000 Hz |
| Connection | Short-lived, signed WebSocket URL |

The custom vocabulary contains AWS service names, infrastructure terminology, environment names and region names. It improves recognition but does not guarantee perfectly accurate transcription.

## Database and status tracking

Deployment requests are tracked using a generated identifier such as `GENAI-STACK-00001`.

The documented database is `INFRAPOC`, with a table called `resource_mapping`.

| Field | Purpose |
| --- | --- |
| `stateful_id` | Unique request tracking identifier |
| `stack_name` | CloudFormation stack name or recorded stack label |
| `created_at` | Request creation timestamp |
| `stack_status` | Deployment status |
| `stack_description` | Stack details or error information |

Example status values include `PENDING`, `IN_PROGRESS`, `CREATE_COMPLETE`, `CREATE_FAILED` and `UPDATE_COMPLETE`. A deployment's actual status is determined by its workflow and CloudFormation outcome.

## Example prompts

Use these in an approved non-production environment to evaluate the POC.

**Single resource**

```text
Create an SNS topic named infrabot-demo-topic in the development
environment in eu-central-1.
```

**Multiple resources with integration**

```text
Create an S3 bucket and an AWS Lambda function in eu-central-1
in the development environment. Configure the Lambda function
to trigger when a new object is uploaded to the bucket.
```

**SNS and Lambda integration**

```text
Create an SNS topic and a Lambda function in the development
environment. Configure the SNS topic to invoke the Lambda function
when a message is published.
```

**Default region**

```text
Create an SQS queue named infrabot-demo-queue in the development
environment.
```

The configured default region is used when no region is provided. Examples are sample requirements, not a guarantee that every generated template is valid or supported.

## Setup and configuration overview

The following is an environment-level setup checklist. Exact repository paths, API route names, deployment commands and account-specific configuration must be taken from the actual project source and approved AWS environment.

1. Set up the Aurora database, tracking table, database secret and required configuration parameters.
2. Configure access to the selected Amazon Bedrock model.
3. Create the five Python Lambda functions with the required environment variables and least-privilege execution roles.
4. Configure `infra_statemachine` to orchestrate stack creation, status polling and database updates.
5. Configure the API Gateway routes for preview, deployment, status lookup and Transcribe session signing, including the required cross-origin handling.
6. Create and activate the Transcribe custom vocabulary in the configured transcription region and language.
7. Update the frontend API URLs and allowed origin configuration for the target environment.
8. Host `index.html` and any supporting frontend assets in S3 and serve them through CloudFront over HTTPS.
9. Test the preview, approval, deployment, stack status lookup, failure reporting and voice transcription flows in an approved test environment.

For the speech Lambda, the documented configuration includes:

| Environment variable | Purpose |
| --- | --- |
| `TRANSCRIBE_REGION` | Region used for Transcribe Streaming |
| `TRANSCRIBE_LANGUAGE` | Recognition language |
| `TRANSCRIBE_VOCABULARY` | Custom vocabulary name |
| `ALLOWED_ORIGIN` | Approved frontend origin |

Use the project configuration for the exact database, model, workflow and API settings. Do not store credentials or secrets in the README or frontend.

## Security and operational considerations

- Review generated YAML before deployment. AI-generated templates can contain invalid settings or unintended changes.
- Use least-privilege permissions and approved AWS accounts, environments, resource policies and deployment roles.
- Keep credentials in authorized AWS secret/configuration services rather than source code.
- Restrict allowed origins to approved frontend origins and keep the API and transcription signing route protected from unauthorized usage.
- The current POC has no SSO. Authentication, authorization and usage controls should be implemented before broader access or production deployment.
- Inspect CloudWatch logs and CloudFormation stack events when deployments fail.
- Keep internal application URLs, account details and screenshots out of public repositories.

## Benefits

- Reduces repetitive manual infrastructure configuration.
- Simplifies the translation of business requirements into infrastructure code.
- Makes infrastructure requests accessible through typed or spoken prompts.
- Preserves a human approval step before provisioning.
- Improves visibility of stack status and failures.
- Demonstrates the application of Generative AI to cloud engineering and DevSecOps.

These are expected benefits demonstrated by the POC workflow; quantified time or cost savings have not been measured.

## Future enhancements

- [ ] AI-based prompt refinement for typed and spoken requests.
- [ ] Secure backend attachment upload, content extraction and processing with Bedrock.
- [ ] SSO using Microsoft Entra ID or Amazon Cognito, role-based access and monthly per-user AI usage limits.
- [ ] Automated CloudFormation YAML validation and security/compliance scanning before deployment.
- [ ] Knowledge base for approved infrastructure standards, naming and tagging policies.
- [ ] AI-assisted deployment error analysis and suggested corrections, subject to approval.
- [ ] AWS architecture diagram generation from CloudFormation YAML.
- [ ] Live deployment progress, deployment history and audit reports.
- [ ] Cost estimation and environment-specific approvals.
- [ ] Controlled stack updates, deletion, drift detection and rollback visibility.
- [ ] Enhanced YAML editor with syntax highlighting and change summaries.

## Project status

The POC supports prompt-based CloudFormation generation and deployment, stack tracking and voice-to-text input. Voice transcription was reported working after resolving CORS and signing issues. Local file selection is implemented in the frontend; attachment processing and AI prompt refinement remain planned features.

This README is based on the current InfraBot technical POC document. The live AWS deployment and repository structure have not been independently verified.
