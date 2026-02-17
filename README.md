# GitHub Actions Task

## 1. Build a Workflow that builds a container image and pushes it to a private Docker registry
### 1. Add credentials
- Store Docker username and password in the repository secrets and variables.
- Store Slack channel ID and Slack bot token in the repository secrets.


### 2. Building the Workflow
```yaml
name: Test and Build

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
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Post text to a Slack channel
        uses: slackapi/slack-github-action@v2.1.1
        with:
          method: chat.postMessage
          token: ${{ secrets.SLACK_BOT_TOKEN }}
          payload: |
            channel: ${{ secrets.SLACK_CHANNEL_ID }}
            text: "${{ github.workflow }} workflow Started."

      - uses: actions/checkout@v4
      - name: Install Deps
        run: pip install -r requirements.txt
      - name: Run App
        run: fastapi run main.py &
      - name: Test App
        run: curl -LSfs http://127.0.0.1:8000/health
  build:
    needs: test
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

    - name: Post text to a Slack channel
      uses: slackapi/slack-github-action@v2.1.1
      with:
        method: chat.postMessage
        token: ${{ secrets.SLACK_BOT_TOKEN }}
        payload: |
          channel: ${{ secrets.SLACK_CHANNEL_ID }}
          text: "${{ github.workflow }} Finished successfully."
```

## 2. Turn On Slack Notifications for Workflow
I used the [Send data using a Slack API and a secret token with required scopes](https://docs.slack.dev/tools/slack-github-action/sending-techniques/sending-data-slack-api-method) Method.

## 3. Pictures
<img width="1914" height="456" alt="image" src="https://github.com/user-attachments/assets/ed96dc3d-7921-4d8c-ab73-db3ae23899e3" />
<img width="1545" height="658" alt="image" src="https://github.com/user-attachments/assets/a1250fef-dd87-471d-a33a-d37b9ebf431b" />
<img width="1549" height="662" alt="image" src="https://github.com/user-attachments/assets/7f6902ed-385b-4d01-b83b-fae09e173ae0" />
<img width="1344" height="134" alt="image" src="https://github.com/user-attachments/assets/b7f821e0-e6bd-4a31-a611-f89773a99edf" />
