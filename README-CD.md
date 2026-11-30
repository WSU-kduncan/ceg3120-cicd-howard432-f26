# Project 7 - Continuous Deployment (CD)

## Project Overview

The goal of this project is to build and test an automated Continuous Deployment (CD) pipeline.

### Objectives

- Script a refresh of running container
- Use GitHub webhooks to keep production up to date
- Validate that a webhook payload came from a trusted sender
- Contrast GitHub webhooks with DockerHub webhooks

### The Deployment Workflow

1. The code/changes are commited and pushed to the repo's `main` branch.
2. The GitHub Action builds the Docker images.
3. The new image gets pushed to DockerHub and includes the :latest tag.
4. The webhook sends a notification after the workflow has been completed.
5. The EC2 webhook service checks the signature and event details.
6. If it passes, the webhook will run the deployment script which will stop and remove the old container, pull the latest image, and then start a new container to replace the one that was removed.
7. The website is updated and can be accessed through the EC2's EIP.

## **2. Tools Used**

| Tool | Role |
| ----------- | ----------- |
| adnanh/webhook | Used to receive/validate the webhook requests |
| AWS | Hosts the deployed website and webhook service using an EC2 |
| Bash | Used to automate the container replacement |
| CSS | Website style |
| HTML | Website build |
| Docker | Website containerization using Apache |
| Docker Desktop | Run the Docker container locally |
| DockerHub | Host Docker images |
| Git/GitHub | Manage source code and webhook config |
| GitHub Actions | Used to build and publish Docker image |
| systemd | Used to start the webhook service |
| Ubuntu/WSL | Terminal for development |
| VSCode | Text/Markdown Editing |

### CD Pipeline Diagram:

```mermaid
flowchart TD
    A[A push to GitHub main occurs]
    B[The GitHub Action builds the Docker image]
    C[DockerHub receives the latest image]
    D[GitHub workflow_run completed event]
    E[EC2 webhook service]
    F{Valid signature and event?}
    G[Reject the request]
    H[Run refresh-container.sh]
    I[Pull the latest Docker image]
    J[Replace the running container]
	K[Updated website running is hosted by Apache]

    A --> B
    B --> C
    B --> D
    D --> E
    E --> F
    F -->|No| G
    F -->|Yes| H
    H --> I
    I --> J
    J --> K
```

# Citations

Source: https://github.com/adnanh/webhook/blob/master/docs/Hook-Definition.md 

Accessed: Hook definition, execution and trigger rules.

Source: https://github.com/christopher-conley/adnanh-webhook/blob/master/docs/Templates.md

Accessed: Webhook Template

Source: https://docs.github.com/en/webhooks/webhook-events-and-payloads

Accessed: workflow_run

Source: stackedit.io

Accessed: Assistance with markdown editing for .md files including CD Pipeline Diagram

Source: https://github.com/pattonsgirl/CEG3120/blob/main/CourseNotes/continuous-deployment.md

Accessed: Understanding what CI/CD is

Source: https://www.atlassian.com/continuous-delivery/principles/continuous-integration-vs-delivery-vs-deployment

Accessed: The differences in CI/CD