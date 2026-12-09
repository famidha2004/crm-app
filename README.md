# Artem Clava — Luxury wall murals and interiors

A responsive static website for Artem Clava, with collections, process, gallery, mobile navigation and an email enquiry form.

## Jenkins agent setup

The complete pipeline in `Jenkinsfile` uses:

```groovy
agent { label 'jenkins' }
```

Configure the Jenkins deployment node with the exact node label `jenkins`.

Before running:

1. Install Docker Engine and Docker CLI on the `jenkins` agent.
2. Grant the Jenkins agent OS account permission to use Docker.
3. Create Jenkins credential ID `dockerhub-creds` as Username with password or token.
4. Allow TCP port `8081` through the agent firewall.
5. Configure the job to use `Jenkinsfile` from this repository branch.

The pipeline validates the site, builds `famidha/crm-app:$BUILD_NUMBER` and `famidha/crm-app:latest`, pushes both images to Docker Hub, and deploys container `artem-clava-site` on port `8081` through the `jenkins` agent.

Visit:

```text
http://<jenkins-agent-host>:8081
```

Run locally:

```sh
docker build -t artem-clava-site .
docker run --rm -p 8081:80 artem-clava-site
```
