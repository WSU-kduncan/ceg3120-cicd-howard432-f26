# CEG3120 - Continuous Integration and Deployment
This repository contains the coursework for Projects 6 and 7.

# Repository Contents

## Documentation
README-CI.md - Walks you through the setup of an automated Continuous Integration (CI) Pipeline. It demonstrates how we can automate repetitive tasks to keep the delivery of software updates consistent by using Docker, DockerHub, and GitHub Actions.

README-CD.md - Project 7 documentation (in progress)

## Important Files Used
[deployment](https://github.com/WSU-kduncan/ceg3120-cicd-howard432-f26/tree/main/deployment) - Contains the webhook file, hooks template file, and refresh container file.

Dockerfile - Builds an apache web server image using my Shiba Inu website. 

.github/workflows - GitHub Actions workflow used to build and publish Docker images.

web-content - HTML and CSS files for the Shiba Inu website.
