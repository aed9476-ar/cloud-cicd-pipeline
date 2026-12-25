# Cloud CI/CD Pipeline

An end-to-end Cloud CI/CD project that automates testing, Docker image building, publishing to Amazon ECR, and deployment to Amazon ECS Fargate using GitHub Actions and AWS OIDC authentication.

## Project Overview

This project demonstrates an automated deployment workflow for a Python Flask application.

Whenever code is pushed to the `main` branch, GitHub Actions runs automated tests, builds a Docker image, pushes the image to Amazon ECR, and deploys a new ECS Task Definition revision to Amazon ECS Fargate.

The pipeline uses GitHub OIDC federation to authenticate with AWS without storing long-lived AWS access keys in GitHub.

## Architecture

```mermaid
flowchart TD
    A[Developer] -->|Git Push| B[GitHub Repository]

    B --> C[GitHub Actions]

    C --> D[Run Pytest]
    C --> E[Build Docker Image]

    D --> F{Both Jobs Successful?}
    E --> F

    F -->|Yes - Push to main| G[GitHub OIDC]
    G --> H[AWS IAM Role]

    H --> I[Amazon ECR]
    I --> J[Push Unique Image Tag]

    J --> K[Render ECS Task Definition]
    K --> L[Register New Task Definition]
    L --> M[Update ECS Service]
    M --> N[Amazon ECS Fargate]

    N --> O[Flask Application]
    O --> P[Amazon CloudWatch Logs]
```

## Technology Stack

- **Application:** Python, Flask
- **Testing:** Pytest
- **Application Server:** Gunicorn
- **Containerization:** Docker
- **CI/CD:** GitHub Actions
- **Container Registry:** Amazon Elastic Container Registry (ECR)
- **Container Orchestration:** Amazon ECS
- **Compute:** AWS Fargate
- **Authentication:** GitHub Actions OIDC and AWS IAM
- **Logging:** Amazon CloudWatch Logs

## CI/CD Workflow

The GitHub Actions workflow consists of four jobs.

### 1. Test

- Checks out the repository.
- Sets up Python 3.14.
- Installs project dependencies.
- Runs automated tests using Pytest.

### 2. Docker Build

- Sets up Docker Buildx.
- Builds the application Docker image.
- Validates the Docker build without pushing the image.

### 3. Push to Amazon ECR

Runs only on pushes to the `main` branch and after the test and Docker build jobs succeed.

- Authenticates with AWS using GitHub OIDC.
- Assumes the `GitHubActionsECRPushRole`.
- Builds and pushes the Docker image to Amazon ECR.
- Uses a unique image tag based on:
  - Git commit SHA
  - GitHub Actions Run ID
  - GitHub Actions Run Attempt

Example:

```text
<commit-sha>-<run-id>-<run-attempt>
```

This provides traceability between application versions and CI/CD executions.

### 4. Deploy to Amazon ECS

Runs after the ECR push job succeeds.

- Authenticates with AWS using GitHub OIDC.
- Assumes the `GitHubActionsECSDeployRole`.
- Renders a new ECS Task Definition using the newly published image.
- Registers a new Task Definition revision.
- Updates the ECS Service.
- Waits for the ECS Service to reach a stable state.

## AWS Infrastructure

### Amazon ECR

- Repository: `cloud-cicd-app`
- Region: `us-east-1`
- Image tag immutability enabled.
- Image scanning on push enabled.
- AES-256 encryption enabled.

### Amazon ECS Fargate

| Configuration | Value |
|---|---|
| Cluster | `cloud-cicd-cluster` |
| Service | `cloud-cicd-service` |
| Task Family | `cloud-cicd-task` |
| Launch Type | Fargate |
| Network Mode | `awsvpc` |
| CPU | 256 (0.25 vCPU) |
| Memory | 512 MiB |
| Container Port | 5000 |
| Log Group | `/ecs/cloud-cicd-app` |
| AWS Region | `us-east-1` |

### IAM and OIDC Security

The project uses separate IAM roles for image publishing and ECS deployment.

**GitHubActionsECRPushRole**
- Authenticates GitHub Actions through OIDC.
- Allows image publishing to the specific ECR repository.
- Uses repository-scoped permissions.

**GitHubActionsECSDeployRole**
- Authenticates GitHub Actions through OIDC.
- Allows registering ECS Task Definitions.
- Allows updating the specific ECS Service.
- Restricts `iam:PassRole` to the ECS Task Execution Role.

**ECS Task Execution Role**
- Allows ECS to retrieve container images from ECR and publish container logs to CloudWatch using the AWS-managed execution policy.

Both GitHub OIDC trust policies restrict access to the configured repository and `main` branch.

## Application Endpoints

| Endpoint | Description |
|---|---|
| `/` | Returns application status |
| `/health` | Health check endpoint |

Example response from `/`:

```json
{
  "message": "Hello from Cloud CI/CD Pipeline!",
  "status": "running"
}
```

Example response from `/health`:

```json
{
  "status": "healthy"
}
```

## Run Locally

Clone the repository:

```bash
git clone https://github.com/aed9476-ar/cloud-cicd-pipeline.git

cd cloud-cicd-pipeline
```

Create and activate a virtual environment:

```bash
python3 -m venv .venv

source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run automated tests:

```bash
python -m pytest -v
```

## Build and Run with Docker

Build the image:

```bash
docker build -t cloud-cicd-app:local .
```

Run the container:

```bash
docker run -d \
  --name cloud-cicd-app \
  -p 5000:5000 \
  cloud-cicd-app:local
```

Test the application:

```bash
curl http://localhost:5000/

curl http://localhost:5000/health
```

Stop and remove the container:

```bash
docker rm -f cloud-cicd-app
```

## Security Considerations

- GitHub Actions uses OIDC federation instead of long-lived AWS credentials.
- IAM permissions are separated by deployment responsibility.
- ECR publishing permissions are restricted to the project repository.
- ECS deployment permissions are scoped to the intended service where supported.
- The ECS application security group restricts inbound application traffic to an authorized source IP.
- ECR image tags are immutable.
- Container logs are collected through Amazon CloudWatch Logs.

## Cost Management

The project uses AWS Fargate with 0.25 vCPU and 512 MiB memory.

To avoid unnecessary compute charges after testing, the ECS Service desired count is set to zero:

```bash
aws ecs update-service \
  --cluster cloud-cicd-cluster \
  --service cloud-cicd-service \
  --desired-count 0 \
  --region us-east-1
```

The ECS cluster, service, task definitions, IAM roles, and ECR repository are retained for future testing and deployments.

Other resources such as ECR image storage, CloudWatch Logs, and the Terraform S3 backend may still incur charges.

## Project Validation

The project was tested through the complete deployment workflow.

- GitHub Actions CI jobs completed successfully.
- Docker image was successfully published to Amazon ECR.
- ECS Task Definition was automatically updated.
- ECS Fargate successfully launched the application.
- Root endpoint returned HTTP 200 OK.
- Health endpoint returned HTTP 200 OK.
- ECS Service was scaled down to zero after validation to control costs.

## Project Screenshots

### Amazon ECR Repository
![Amazon ECR Repository](docs/images/ecr-repository.jpg)

### ECS Task Definition
![ECS Task Definition](docs/images/ecs-task-definition.jpg)

### ECS Container Configuration
![ECS Container Configuration](docs/images/ecs-container-configuration.jpg)

### CloudWatch Logs
![CloudWatch Logs](docs/images/cloudwatch-logs.jpg)

## Future Improvements

- Add automated deployment approval.
- Implement deployment rollback strategies.
- Improve monitoring and alerting.
- Add security scanning for container images.
- Introduce infrastructure provisioning through Terraform.

## Author

**Ahmed Diab**

GitHub: [aed9476-ar](https://github.com/aed9476-ar)

Project Repository: [cloud-cicd-pipeline](https://github.com/aed9476-ar/cloud-cicd-pipeline)
