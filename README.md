## Express App by Helm

This repository contains Helm chart for Express app deployment on EKS through GitLab CI.


### Express app image repo:
[https://hub.docker.com/r/zeelz/express-gitlab](https://hub.docker.com/r/zeelz/express-gitlab)


### Environment variables

- PORT (optional)
- DB_USER
- DB_HOST
- DB_NAME
- DB_PASSWORD (optional)
- DB_PORT

### Available routes

- GET /
- GET /users
- POST /users {name, email}


Git Remote:
origin  gitlab:Zeelz/helm-deployment-express-app.git

Working branch: main

git commit -am "Update ..." -m "..." && git push -uf origin main

## GITLAB-CI

#### main pipeline file: `.gitlab-ci.yml`
#### local imports: `.gitlab/ci/`

  ### comment/uncomment to run or not run

  ####  Docker build, push & scan 
  - local: .gitlab/ci/docker-build-push.yml

  #### Deploy with Helm to EKS
  
  Deploys express app managed by Helm to a provisioned EKS cluster
  (eks cluster provisoned by another repo - aws-eks-infra)

  - local: .gitlab/ci/eks-helm-deploy.yml (needs docker build & push)

  Helm assets: `/helm/express-app/`