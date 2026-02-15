# GitHub Actions Task

## 1. Build a Workflow that builds a container image and pushes it to a private Docker registry
### 1. Add credentials
Store Docker username and password in the repository secrets and variables.

### 2. Building the Workflow
```yaml
name: Docker Image CI

on:
  workflow_dispatch:
    inputs:
      image_tag:
        description: Docker Image Tag
        default: ''
        type: string
        required: false
       
  push:
    branches: [ "main" ]
    paths-ignore:
      - '**.md'
  pull_request:
    branches: [ "main" ]
    paths-ignore:
      - '**.md'

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Get Image Tag
      id: tag
      run: |
        if [[ -z "${{ inputs.image_tag }}" ]]; then
          echo "tag=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"
        else
            echo "tag=${{ inputs.image_tag }}" >> "$GITHUB_OUTPUT"
        fi
      
    - name: Login to Docker
      uses: docker/login-action@v3
      with:
        username: ${{ vars.DOCKER_USER }}
        password: ${{ secrets.DOCKER_AT }}

    - name: Build and push
      uses: docker/build-push-action@v6
      with:
        push: true
        tags: |
         ${{ github.repository }}:${{ steps.tag.outputs.tag }}
         ${{ github.repository }}
```
<img width="1333" height="318" alt="image" src="https://github.com/user-attachments/assets/1a4b6c01-65ef-4fa4-a5a5-d91eb737cc00" />
<img width="1872" height="448" alt="image" src="https://github.com/user-attachments/assets/df90c851-2fb2-4a9d-96d5-44fd25122fb9" />
<img width="1882" height="745" alt="image" src="https://github.com/user-attachments/assets/f5e5f97e-ce97-40d7-9a41-3dfd61eff8a6" />



## 2. Turn On Slack Notifications for Workflow
### 1. Inside Slack, Get The Endid App
### 2. Configure it with your GitHub account and the repository you want it to check
### 3. Configure it with the channel you want to be notified on
### 4. Start a workflow and test it
