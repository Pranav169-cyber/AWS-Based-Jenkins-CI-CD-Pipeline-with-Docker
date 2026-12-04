# Jenkins CI/CD Pipeline with Docker on AWS EC2

A practical DevOps project demonstrating source-code management with GitHub, automated builds with Jenkins, containerization with Docker, and deployment of a website on AWS EC2.

> **Project status / evidence note:** The supplied setup notes describe a *Waso Strategy* website downloaded from Tooplate. The supplied screenshots show a website headed **GRAPHENE-GRID** and a GitHub repository named **graphene-grid-website**. Keep the website/repository names consistent with the code you actually deployed before publishing this README. The screenshots are included as supplied and are not altered.

## 1. Project overview

The project uses three Ubuntu EC2 instances:

| Node | Role | Main components |
|---|---|---|
| `dev-server` | Development and source-code preparation | Website files, Git |
| `jenkins-master` | CI orchestration and job configuration | Jenkins, Java 21, Git, Docker |
| `jenkins-slave` | Remote build/deployment agent | Java 21, Git, Docker, Jenkins agent |

**AMI:** Ubuntu Server 24.04 LTS (HVM), SSD Volume Type  
**Instance type in the supplied notes:** `c7i-flex.large`  
**Container port mapping:** host TCP `5000` → container TCP `80`  
**Website access:** `http://<JENKINS-MASTER-PUBLIC-IP>:5000` (for a build running on the master) or `http://<AGENT-PUBLIC-IP>:5000` (for a build running on the agent).

## 2. Architecture

```mermaid
flowchart LR
    U[Developer] -->|edit website files| DEV[dev-server<br/>Ubuntu 24.04]
    DEV -->|git push| GH[GitHub repository]
    GH -->|webhook event| JM[Jenkins master<br/>Port 8080]
    JM -->|Freestyle job / built-in node| DM[Docker on Jenkins master]
    JM -->|Matrix job / agent node| JS[Jenkins slave agent]
    JS --> DS[Docker on Jenkins slave]
    DM --> CM[Website container<br/>Host 5000 : Container 80]
    DS --> CS[Website container<br/>Host 5000 : Container 80]
    V1[Browser] -->|HTTP :5000| CM
    V2[Browser] -->|HTTP :5000| CS
```

### Pipeline flow

1. Developer edits the website on `dev-server`.
2. Developer commits and pushes the changes to GitHub.
3. GitHub sends a webhook to Jenkins at `/github-webhook/`.
4. Jenkins checks out the repository and starts the configured job.
5. The job builds a Docker image from the repository's `Dockerfile`.
6. Jenkins removes the previous container (if present) and starts a new container.
7. In the matrix configuration, the build can run on both the Jenkins built-in node and the configured agent (`jenkins-slave`).
8. The website is served by Apache inside the container on port `80`, published on host port `5000`.

## 3. Development server setup

The supplied notes use the Tooplate template archive:

```bash
cd /root
wget https://www.tooplate.com/zip-templates/2130_waso_strategy.zip
apt-get update -y
apt install unzip -y
unzip 2130_waso_strategy.zip
cd /root/2130_waso_strategy
```

Create `Dockerfile` in the website project directory:

```dockerfile
FROM ubuntu
RUN apt-get update -y
RUN apt-get install -y apache2
COPY . /var/www/html
CMD ["/usr/sbin/apache2ctl", "-D", "FOREGROUND"]
```

Initialize Git and push the project:

```bash
apt install git -y
git init
git add .
git commit -m "Initial commit website"
git branch -M master
git remote add origin https://github.com/<your-username>/<your-repository>.git
git push -u origin master
```

Replace the placeholder GitHub URL with your actual repository URL. If the repository already exists locally, do not add the same remote a second time.

## 4. Jenkins master setup

Install Java 21 and Jenkins on Ubuntu:

```bash
apt update -y
apt install fontconfig openjdk-21-jre -y

mkdir -p /etc/apt/keyrings
wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key

echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc] \
https://pkg.jenkins.io/debian-stable binary/" \
  | tee /etc/apt/sources.list.d/jenkins.list > /dev/null

apt update -y
apt install jenkins -y
systemctl enable --now jenkins
systemctl status jenkins
```

Install Git and Docker:

```bash
apt install git docker.io -y
systemctl enable --now docker
```

The supplied notes grant Jenkins passwordless sudo by adding this line with `visudo`:

```text
jenkins ALL=(ALL) NOPASSWD: ALL
```

**Security recommendation:** This grants Jenkins broad root-level capability. For a real environment, prefer narrowly scoped permissions and carefully review every command that Jenkins can execute.

## 5. GitHub webhook

In the GitHub repository:

1. Open **Settings → Webhooks → Add webhook**.
2. Set the payload URL to:

   `http://<JENKINS-PUBLIC-IP>:8080/github-webhook/`

3. Select the content type expected by the Jenkins GitHub integration (commonly `application/json`).
4. Select the push event.
5. Save the webhook and verify delivery in GitHub's webhook delivery history.

Jenkins must be reachable from GitHub on port `8080`. Restrict inbound access to trusted sources where practical; do not leave Jenkins publicly exposed without authentication and appropriate network controls.

## 6. Jenkins Freestyle job (built-in node)

Create a Freestyle project (the supplied screenshots show a job named `freestyle-job`):

- **Source Code Management → Git:** enter the GitHub repository URL and credentials if required.
- **Build Triggers:** enable **GitHub hook trigger for GITScm polling**.
- **Restrict where this project can be run:** use the built-in node for the master build.
- **Build Steps → Execute shell:** use:

```bash
sudo docker rm -f container1 || true
sudo docker build -t webserver-image .
sudo docker run -d --name container1 -p 5000:80 webserver-image
```

Run the job manually once to confirm that checkout, image build, and container startup work. Then open:

`http://<JENKINS-MASTER-PUBLIC-IP>:5000`

The Jenkins host's security group must allow inbound TCP `5000` from your intended client IP range.

## 7. Jenkins slave (agent) setup

On `jenkins-slave`:

```bash
apt update -y
apt install fontconfig openjdk-21-jre git docker.io -y
systemctl enable --now docker
```

The packages alone do **not** connect the slave to Jenkins. In Jenkins, create/configure an agent node and complete the selected launch method (for example, SSH launch or an inbound agent). Configure the agent name/label consistently with the job's matrix axis, provide the required credentials, and verify that the node is online.

Ensure the agent account can run Docker. Prefer a dedicated least-privilege setup; membership in the `docker` group is effectively root-equivalent on the host.

## 8. Multi-configuration (matrix) job

Create a **Multi-configuration project**:

- Configure the same Git repository and branch.
- Enable **GitHub hook trigger for GITScm polling**.
- Under **Configuration Matrix**, add an axis that targets the built-in node and the connected slave agent. The screenshots show a matrix agent axis and a node-label restriction configuration.
- Add the Docker build/run shell step:

```bash
sudo docker rm -f container1 || true
sudo docker build -t webserver-image .
sudo docker run -d --name container1 -p 5000:80 webserver-image
```

Build once manually, then push a source change from the development server. Jenkins should trigger the matrix job and execute the configured combinations.

**Important:** If both nodes run the container, each node has its own Docker daemon and its own container. The site is reached through the public IP of the node where that build ran. If both nodes use host port `5000`, that is fine because they are separate EC2 machines. If you want a single public endpoint, add a load balancer or reverse proxy and configure health checks; that component is not shown in the supplied notes/screenshots.

## 9. Updating the website

On the development server, edit the relevant website file (for example, `index.html`) and push the change:

```bash
git add .
git commit -m "Updated website content"
git push origin master
```

GitHub receives the commit and sends the webhook to Jenkins. Jenkins checks out the latest commit, rebuilds the Docker image, and replaces the running container according to the job configuration.

## 10. Screenshots

| Live Graphene-Grid Website (`:5000`) | AWS EC2 Instances (`ap-south-1a`) |
| :---: | :---: |
| ![Live Graphene-Grid Website](screenshots/01-website-homepage-graphene-grid.png) | ![AWS EC2 Instances](screenshots/02-aws-ec2-instances-overview.png) |

| AWS Security Group (`devops-sg`) | Jenkins Freestyle Job Dashboard |
| :---: | :---: |
| ![AWS Security Group](screenshots/03-aws-security-group-inbound-rules.png) | ![Jenkins Freestyle Job](screenshots/04-jenkins-freestyle-job-dashboard.png) |

| Jenkins Git Source Code Management | Jenkins GitHub Webhook Trigger |
| :---: | :---: |
| ![Jenkins Git SCM](screenshots/05-jenkins-git-source-code-management.png) | ![Jenkins GitHub Trigger](screenshots/06-jenkins-github-webhook-trigger.png) |

| Jenkins Docker Build Shell Step | GitHub Repository (`graphene-grid-website`) |
| :---: | :---: |
| ![Jenkins Docker Shell Step](screenshots/07-jenkins-docker-build-shell-step.png) | ![GitHub Repository](screenshots/08-github-project-repository.png) |

| Jenkins Slave Agent Connection Log | Jenkins Matrix Configuration (`Agents`) |
| :---: | :---: |
| ![Jenkins Agent Log](screenshots/09-jenkins-agent-connection-console-log.png) | ![Jenkins Matrix Axis](screenshots/10-jenkins-matrix-configuration-agent-axis.png) |

| Jenkins General Node Restriction (`built-in`) | |
| :---: | :---: |
| ![Jenkins Node Restriction](screenshots/11-jenkins-job-general-node-label-restriction.png) | |

## 11. Validation and troubleshooting checklist

- [ ] All three EC2 instances are running and have the intended roles.
- [ ] Jenkins service is active on the master.
- [ ] Jenkins UI is reachable on TCP `8080` from an allowed IP.
- [ ] GitHub webhook delivery succeeds.
- [ ] Jenkins can clone the repository.
- [ ] Docker commands work for the Jenkins execution user.
- [ ] The agent is online and has the intended label.
- [ ] Freestyle job builds successfully on the built-in node.
- [ ] Matrix job runs on the intended nodes.
- [ ] Container is running: `docker ps`.
- [ ] Container logs are clean: `docker logs container1`.
- [ ] Website responds on the correct node's public IP and TCP `5000`.

Useful commands:

```bash
docker ps
docker images
docker stats
docker logs container1
systemctl status jenkins
systemctl status docker
```

## 12. Scope and items to confirm before publishing

The notes/screenshots do not establish all of the following, so confirm them in your environment before claiming them as completed:

- The exact public IPs, instance IDs, and security-group rules.
- Whether the website deployed is Waso Strategy or Graphene-Grid.
- The actual GitHub repository URL and branch name.
- The exact Jenkins agent launch method and successful online status.
- Whether the final matrix job successfully ran on both nodes.
- Whether port `5000` is intentionally open to the internet or restricted.
- Whether a load balancer/reverse proxy is part of the final deployment (not included in the supplied steps).

---

## Technologies used

AWS EC2 · Ubuntu Server 24.04 LTS · Jenkins · Git · GitHub Webhooks · Docker · Apache HTTP Server · Linux · CI/CD
