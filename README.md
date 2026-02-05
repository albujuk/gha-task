# GitHub Actions Task

## 1. Build a Workflow that builds a container image and pushes it to a private Docker registry
### 1. Add credentials
Store Docker username and password in the repository secrets and variables.

### 2. Building the Workflow
```yaml
name: Docker Image CI

on:
  push:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - id: hash
      uses: prompt/actions-commit-hash@v3
      
    - name: Login to Docker
      run: echo ${{ secrets.DOCKER_AT }} | docker login -u ${{ vars.DOCKER_USER }} --password-stdin
    - name: Build the Docker image
      run: docker build . --file Dockerfile --tag ${{ github.repository }}:${{ steps.hash.outputs.short }}
    - name: Publish Docker Image
      run: docker push  ${{ github.repository }}:${{ steps.hash.outputs.short }}
```

## 2. Turn On Slack Notifications for Workflow
### 1. Inside Slack, Get The Endid App
### 2. Configure it with your GitHub account and the repository you want it to check
### 3. Configure it with the channel you want to be notified on
### 4. Start a workflow and test it
