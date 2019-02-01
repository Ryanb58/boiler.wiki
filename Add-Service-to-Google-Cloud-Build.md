1) Open your google cloud console and locate the `Cloud Build` tool.
2) Head to the Trigger page and click `Add trigger`.
3) Choose source: Github
4) Select the repo you want to be built.
4) Give the trigger a good name.

Example: `New Account Service Release`

5) Trigger type: Tag
6) Image name: `gcr.io/driven-copilot-230019/boiler/accounts:$TAG_NAME`
7) Create trigger.
