# CI/CD Python App with Azure DevOps and AWS EC2

I had to build and deploy a Python application using Azure DevOps and AWS EC2.

### Azure DevOps setup
I pushed the code into Azure Repos and created a pipeline in Azure DevOps.

At first I wanted to use the normal hosted pipeline agent, but my account did not have the free parallelism enabled, so I had to switch to a self-hosted agent.

### CI/CD pipeline
The pipeline does these steps:
- install Python dependencies
- run the unit tests
- create a zip archive
- copy the archive to EC2 with SCP
- connect to EC2 with SSH
- unzip the files
- install requirements
- start the app

## Challenges I had

The biggest problems were related to:
- AWS networking
- SSH connection
- private key permissions on Windows
- getting the Azure DevOps pipeline to use the key correctly
- self-hosted agent setup

At first, the SSH connection did not work because of networking setup and wrong assumptions about the instance access.

Then I had a lot of problems with the `.pem` key:
- sometimes the file was not found
- sometimes the permissions were too open
- OpenSSH refused to use it
- later the pipeline also had issues using the key correctly