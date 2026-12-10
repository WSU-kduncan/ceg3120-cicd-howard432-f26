# Project 7 - Continuous Deployment (CD)

## Project Overview

The goal of this project is to connect the Continuous Integration (CI) process with Continuous Deployment (CD) to automate the delivery of website updates from GitHub to an AWS EC2 instance. This eliminates the need to manually connect to the EC2 server and deploy each update.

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
6. If it passes, the webhook will run the deployment script which will stop and remove the old container, pull the latest image, and then start a new container to replace the one that was removed. (If it fails, it will reject and not run the deployment script)
7. The website is updated and can be accessed through the EC2's EIP.

### Tools Used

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

## Part 1 - Script a Refresh

### 1. EC2 instance details
The server runs on an EC2 instance created manually in AWS.

![EC2 creation](Project7-CD/images/running-instance-p7.png)
*This image shows the EC2 successfully running.*

| Setting | Configuration Details |
| ----------- | ----------- |
| Instance Name | howard-CD-project-server |
| OS | Ubuntu Server 26.04 LTS |
| AMI | ami-0c30b7300f5fb34cd |
| Instance Type | t2.medium |
| Architecture | 64 bit x86 |
| Volume Storage | 30 GiB |
| Elastic IP | 54.160.64.94 |
| Private IP | 172.31.36.133 |

![EC2 inbound rules](Project7-CD/images/inbound-rules-p7.png)
*This image shows the inbound rules configured for the EC2 instance.*

| Port | Protocol | Source | Use |
| ----------- | ----------- | ----------- | ----------- |
| 22 | TCP | My home public IP /32 | SSH from home |
| 22 | TCP | 130.108.0.0/16 | SSH from WSU |
| 80 | TCP | 0.0.0.0/0 | Public Website traffic |
| 9000 | TCP | My home public IP /32 | To test the Webhook |
| 9000 | TCP | GitHub webhook IPv4 ranges (listed below) | GitHub webhook delivery |

Configured GitHub IPv4 ranges:

`curl -s https://api.github.com/meta | jq -r '.hooks[]'`

- `9.234.106.48/28`
- `9.234.98.160/28`
- `9.234.98.176/28`
- `192.30.252.0/22`
- `185.199.108.0/22`
- `140.82.112.0/20`
- `143.55.64.0/20`

### 2. Docker setup on EC2
- Install Docker on Ubuntu EC2

```
sudo apt update
sudo apt install -y docker.io
```

- Check to make sure Docker service is enabled/running:

`sudo systemctl status docker --no-pager`

![docker enabled](Project7-CD/images/docker-installed-running-p7.png)
*This image shows docker installed and running successfully.*

- Add ubuntu user to Docker group so commands can be ran without `sudo`.

```
sudo usermod -aG docker ubuntu
newgrp docker
```

- To check version:

`docker --version`

- Docker version returned:

`Docker version 29.1.3, build 29.1.3-0ubuntu4.1`


### 3. EC2 Testing
- Image used:

mandyhoward21/howard-cicd-f26:latest

- Image pulled from Dockerhub using:

`docker pull mandyhoward21/howard-cicd-f26:latest`

![docker pull](Project7-CD/images/dh-image-pull-p7.png)
*This image shows the EC2 instance successfully pulling the image from DockerHub.*

- Check local images:

`docker images`

- Run a test container:

`docker run -d --name howard-cd-test -p 80:80 mandyhoward21/howard-cicd-f26:latest`

The `-d` flag runs the container detached in the background. The `-p 80:80` option maps the host port 80 to the container port 80.

- Check to see if container is running:

`docker ps`

![running container](Project7-CD/images/container-running-p7.png)
*This image shows the test website container running with port mapping.*

- Verify that website is running using a browser (Chrome):

<http://54.160.64.94>

![website running ec2](Project7-CD/images/website-browser-eip-p7.png)
*This image shows the website being ran through the EC2's elastic IP address.*

- Stopped and removed the test container:

```
docker stop howard-cd-test
docker rm howard-cd-test
```

### 4. Container Refresh Script
The refresh script can be found here: [refresh-container.sh](https://github.com/WSU-kduncan/ceg3120-cicd-howard432-f26/blob/main/deployment/refresh-container.sh "refresh-container.sh")

Script with breakdown:

```
#!/bin/bash *shows Bash is the script interpreter*

set -e *stops the script if a command fails, unless it is intentional*

IMAGE="mandyhoward21/howard-cicd-f26:latest" *image name is stored*
CONTAINER="howard-cd-app" *stores container name*

echo "Stopping the old container..."
docker stop "$CONTAINER" 2>/dev/null || true

echo "Removing the old container..."
docker rm "$CONTAINER" 2>/dev/null || true

echo "Pulling the latest docker image..."
docker pull "$IMAGE"

echo "Starting the new container..."
docker run -d \
  --name "$CONTAINER" \
  --restart unless-stopped \
  -p 80:80 \
  "$IMAGE"

echo "The Deployment is Complete" *final message to show the script is over*
```

![script](Project7-CD/images/rm-test-deployment-script-success-p7.png)
*This image shows the script stopping, removing, pulling, and running the docker image.*


## Part 2 - Listen

### 1. Webhook Listener Configuration on EC2
The `adnanh/webhook` program was installed on the EC2 instance. The webhook listener gets the HTTP requests and makes sure that it matches the hook definition. If it passes, it will run the Bash Script.

```
sudo apt update
sundo apt install -y webhook
```

- Check current version:
 
`webhook --version`

Returned: webhook version 2.8.0

- The hook definition can be found here: [hooks.json.tmpl](https://github.com/WSU-kduncan/ceg3120-cicd-howard432-f26/blob/main/deployment/hooks.json.tmpl "hooks.json.tmpl")

- Hook ID:
howard-CD-deploy

- Configured Command:
/home/ubuntu/deployment/refresh-container.sh

- All checks must pass before the script will execute because of the hooks `and` rule.
1. `X-Hub-Signature-256` header has to have a valid HMAC-SHA256 signature with the shared webhook secret.
2. `X-GitHub-Event` has to find the event as `workflow_run`.
3. The payload action has to be completed.
4. `workflow_run.conclusion` must show success.

IMPORTANT: **Do not store the secret in the GitHub repo.** One option is to store it on the EC2 instance with permissions given to restrict access. The hook reads the secret from the environment using `getenv`, which is restricted to root access. I chose not to add the secret in this README on purpose. 

### 2. Webhook Service Configuration on EC2

A systemd override was configured on the EC2 so that the original service file would not have to be changed. The `override.conf` file was created in a new directory called `webhook.service.d`. This is used to configure the webhook service to load the environment file, which contains the GitHub webhook secret. It also tells which command and configuration should be used to start the webhook listener.

`/etc/systemd/system/webhook.service.d/override.conf`

EnvironmentFile= (Similar to Environment=, but it reads the environment *variables* from a text file) was used so that the webhook secret could be loaded from a separate file on the EC2. Linux ownership and file permissions were used to restrict access, that way the secret does not have to be hardcoded in the repo. The HMAC-SHA256 signature validation is used to authenticate the incoming webhook requests. The override file contents are as follows: 

```
[Service]
EnvironmentFile=/etc/howard-cd-webhook.env
ExecStart=
ExecStart=/usr/bin/webhook -nopanic -verbose -hooks /home/ubuntu/deployment/hooks.json.tmpl -template -port 9000
```

Webhook service logs were checked with: 

`sudo journalctl -u webhook -f`

The logs showed that the template file was loaded and the hook was available. 

![hook loaded](Project7-CD/images/hook-loaded-p7.png)
*This image shows that the webhook service is loading and that the hook definition is being made available.*

The service got reloaded, enabled, and then started using:

```
sudo systemctl daemon-reload
sudo systemctl enable --now webhook
```

The state of the service was checked with: 

```
sudo systemctl is-active webhook
sudo systemctl is-enabled webhook
```

Results:
active
enabled

The service was checked after the instance was rebooted. It returned both `active` and `enabled` and then the hook definiton loaded once more.

![service active](Project7-CD/images/webhook-service-success-p7.png)
*This image shows the webhook active and running.*

## Part 3 - Send a Payload

### 1. GitHub Webhook Configuration
A webhook was created on the repo's Settings &rarr Webhooks page.

| Setting | Config |
|--|--|
| Payload URL | `ttp://54.160.64.94:9000/hooks/howard-CD-deploy` |
| Type | `application/json` |
| Secret | Shared secret that was configured on the EC2 |
| Event | Workflow runs |
| Active | Enabled |
| SSL verification | Not used - endpoint uses HTTP |

The webhook uses the EC2's elastic IP so that the destination remains stable. The hook ID is in the URL so that the webhhok service can choose the right definition. 

### 2. Event

## How GitHub Webhooks Trigger Deployment

When the GitHub Actions complete successfully, building and publishing the new Docker image to DockerHub, GitHub sends a `workflow_run` webhook notification to the EC2. The webhook listener receives the notification on Port 9000.

The webhook listener uses `hooks.json.tmpl` to evaluate the incoming request. The configuration checks to see if the webhook signature matches and if the event is a completed and successful workflow. All conditions must pass before deployment is triggered.

Once the request passes the validation rules, the webhook executes `refresh-container.sh`, which pulls the latest Docker image from DockerHub, removes the previous container, and starts a new container that runs the updated website.

This allows the EC2 to automatically deploy any updates made after a successful GitHub Actions workflow without requiring manually connecting to the server.

### 3. Verify Payload was Delivered
Use GH Recent Deliveries. 

![payload delivery](Project7-CD/images/gh-wh-delivery-success-p7.png)
*This images shows the workflow event was completed successfully.*

### 4. Only validated requests can trigger the deployment
The hook uses HMAC-SHA256 validation with the shared secret. (The secret is stored in Github Secrets and on the EC2 in an environment file). 

A request with an invalid signature was sent to the hook endpoint as a negative test.

![invalid sig rejected](Project7-CD/images/invalid-sig-rejected-p7.png)

The container ID was checked before and after the invalid request:

Before: 2f33684e9d2d
After:  2f33684e9d2d

### 5. GitHub webhooks vs. Dockerhub webhooks

|Comparison |	GitHub webhook |	DockerHub webhook |
|--|--|--|
|Sender|	GitHub	|DockerHub|
|Event	|Repository or workflow event	|Image push or repository event|
|When it occurs	|At the configured GitHub event, such as workflow completion|	After the relevant DockerHub image event|
|Information	|Can include workflow action, conclusion, branch, and run information	|Provides DockerHub repository/image event information|
|Verification	|This project checks GitHub's HMAC-SHA256 signature	A receiving service needs an appropriate verification method for the DockerHub notification|
|Role in this project	|Selected to trigger deployment after the image workflow succeeds	|Could be used to notify the server that an image was pushed|

## Troubleshooting and Issues Experienced
The following issues occurred while I was setting up and testing. I worked on researching the issues and correcting them before the successful deployment test. The final configuration is provided in Parts 1-3.

1. GitHub Action used the wrong Docker build context

Problem: I initially built the workflow using `./Project6-CI`, and the `Dockerfile` and `web-content` were in that folder. I moved `Dockerfile` and `web-content` to the root directory. This caused a build error.

Fix: I changed the `context` value for the Docker build steps to `.` in the workflows. It was then able to build and push the image successfully.

2. DockerHub rejected workflow login

Problem: My Docker image push failed because DockerHub rejected the username/password that I entered.

Fix: I regenerated the DockerHub access token and secret was updated. The workflow could then authenticate and publish the image.

3. Webhook service initially could not load the hook definition

Problem: When I was first setting up the webhook, it reported that it could not load the hooks file. The definition was sstored in a different location.

Fix: Fixed the template location, reloaded and restarted the service and then checked the logs to make sure that `howard-CD-deploy` loaded.

## Citations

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

Source: https://www.freedesktop.org/software/systemd/man/latest/systemd.exec
https://github.com/coreos/docs/blob/master/os/using-environment-variables-in-systemd-units.md

Accessed: Information about the EnvironmentFile= and creating an environment file for the secret


