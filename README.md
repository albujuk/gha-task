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
<img width="1333" height="318" alt="image" src="https://github.com/user-attachments/assets/1a4b6c01-65ef-4fa4-a5a5-d91eb737cc00" />
<img width="1872" height="448" alt="image" src="https://github.com/user-attachments/assets/df90c851-2fb2-4a9d-96d5-44fd25122fb9" />
<img width="1882" height="745" alt="image" src="https://github.com/user-attachments/assets/f5e5f97e-ce97-40d7-9a41-3dfd61eff8a6" />



## 2. Turn On Slack Notifications for Workflow
### 1. Inside Slack, Get The Endid App
### 2. Configure it with your GitHub account and the repository you want it to check
### 3. Configure it with the channel you want to be notified on
### 4. Start a workflow and test it
