# 📝 My Technical Notes – StudentCRUD

## About My Work

For this assignment, I worked on my StudentCRUD project, which I had already developed using Java and Spring Boot.

My main goal was to run the project using Docker and connect it to MySQL.

I also worked with Git and GitHub to save my changes and document the steps I completed.

I had some problems while working on the assignment, but I was able to solve them and continue.

## 🐳 Working with Docker

I started by preparing a Dockerfile for my Spring Boot project.

I used a multi-stage Dockerfile, so Maven builds the project in one stage, and Java runs it in another stage.

After that, I created a `docker-compose.yml` file to run the application and MySQL together.

These are the main commands I used:

- `docker compose config --quiet`
- `docker compose up --build -d`
- `docker compose ps`
- `docker compose down`

I also used `docker info` when I needed to check Docker.

## ⚠️ Problems I Faced

### 1. Docker Engine Was Not Running

The first problem I faced was with Docker Desktop.

When I tried to run Docker commands, I got an error because Docker Engine was not running.

I opened Docker Desktop and checked Docker using `docker info`.

After Docker started correctly, I tried the commands again, and they worked.

### 2. MySQL Connection Problem

I also had a problem connecting my Spring Boot application to MySQL.

At first, the database connection used `localhost`.

I changed the configuration to use `db`, which is the MySQL service name in Docker Compose.

After that, the application was able to connect to the database.

### 3. PowerShell Scripts Problem

I created three scripts to make Docker commands easier.

When I first tried to run a script, PowerShell blocked it because of the execution policy.

I solved this by running the script with `powershell.exe` and the `-ExecutionPolicy RemoteSigned` option.

Then I tested the start, status, and stop scripts, and they worked.

### 4. GitHub Authentication Problem

I also had an issue when trying to authenticate with GitHub.

I checked my Git credentials and completed the sign-in through the browser.

After that, I was able to push my project changes to GitHub.

## ✅ Testing My Project

After fixing the Docker and database problems, I tested my REST API.

I tried adding a new student and checking that the information was saved.

Then I used the student ID to view the record and update its information.

I also tested deleting the student and checking the student list again.

I tested all five API operations:

- GET
- POST
- PUT
- DELETE
- GET by ID

The API requests worked as expected.

I also checked that both the application and MySQL containers were healthy.

My Maven package build succeeded, but I skipped the automated tests.

## ⭐ Bonus Tasks

I completed the following bonus tasks:

**Bonus A – Docker Compose**

I used Docker Compose to run my application and MySQL together.

**Bonus B – GitHub Actions**

I created a workflow to build my Docker image on GitHub.

I checked its result, and the build was successful.

**Bonus C – Multi-stage Build**

I used a multi-stage Dockerfile to separate building the project from running it.

**Bonus D – Healthcheck**

I added Spring Boot Actuator and tested the health endpoint.

The application returned `UP`, and the Docker containers were healthy.

**Bonus E – PowerShell Scripts**

I created and tested three scripts: `start.ps1`, `status.ps1`, and `stop.ps1`.

**Bonus G – Pull Request**

I created a new Git branch, made a change to the GitHub Actions workflow, and opened Pull Request #1.

I checked the workflow results before merging the Pull Request into `main`.

## 💡 What I Learned

### What was the biggest Docker problem?

For me, the biggest Docker problem was getting everything to run correctly at the beginning.

Docker Engine was not running, so I could not start my containers.

After fixing that, I also needed to correct the MySQL connection.

I learned that I should first check Docker Desktop and the container configuration when something does not work.

### What did I learn from Git and GitHub?

I learned more about organizing my project using Git.

I practiced making commits, pushing changes, creating a new branch, and opening a Pull Request.

I also saw how GitHub Actions can build my Docker image automatically.

One thing I liked was that I could check whether my changes worked before merging them into the main branch.

## 🔐 Security

I stored my database passwords in a local `.env` file instead of writing them directly in the project documentation.

I added `.env` to `.gitignore` so I would not upload my passwords to GitHub.

## 📸 Documentation

I took screenshots while testing the project and saved them in `docs/screenshots/`.

These screenshots show the Docker commands, API tests, health checks, PowerShell scripts, GitHub Actions, and Pull Request.

---

# 🚀 OS Lab Assignment #3 – VPS Deployment

## About My Work

For Assignment #3, I continued working on my StudentCRUD project from Assignment #2.

My goal was to deploy the Dockerized application on a remote Ubuntu server instead of running it only on my computer.

I used iximiuz Labs as my deployment environment.

## ⚠️ Deployment Problems I Faced

### 1. Cloud Provider Registration Problems

At first, I tried to use Microsoft Azure and Oracle Cloud.

I faced problems with account registration and verification, so I decided to look for another deployment environment.

After trying different options, I chose iximiuz Labs based on my instructor's recommendation.

### 2. Limited Playground Time

I used the free Ubuntu 26.04 Playground on iximiuz Labs.

One problem was the limited session time. When the session ended, I lost the files and tools that I had prepared on the remote server.

Fortunately, my project was already saved on GitHub, and I had saved my screenshots on my computer.

I started a new session and repeated the necessary setup commands.

### 3. Docker Was Not Installed

When I checked Docker on the Ubuntu server, I received a command not found error.

I installed Docker and Docker Compose using:

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2
```

Then I started Docker using:

```bash
sudo systemctl start docker
```

I checked the installation using:

```bash
docker --version
docker compose version
sudo docker info
```

Docker was installed successfully, and I was able to continue.

### 4. Maven Connection Problem

After cloning my project from GitHub, I tried to build and run it using Docker Compose.

However, Maven could not download the required Spring Boot dependencies.

The error message included:

```text
Connection reset by peer
```

I tested the connection to Maven Central and alternative Maven repositories using curl, but the connection still failed.

Instead of changing my Java code or Spring Boot version, I decided to build the Docker image outside the remote server.

### 5. Slow Internet During Docker Image Upload

I successfully built the Docker image on my computer.

However, when I tried to push the image to Docker Hub, my internet connection was too slow, and the upload failed several times.

One of the errors I received was:

```text
write: broken pipe
```

I changed the Docker Engine configuration to reduce the number of concurrent uploads:

```json
"max-concurrent-uploads": 1
```

This reduced the number of simultaneous uploads, but the connection was still too slow to complete the process reliably.

### 6. Using GitHub Actions as a Solution

To solve the image upload problem, I updated my existing GitHub Actions workflow.

I added steps to log in to Docker Hub, tag the Docker image, and push it to my Docker Hub repository.

I created a Docker Hub Access Token and stored the credentials in GitHub Actions Secrets:

- DOCKERHUB_USERNAME
- DOCKERHUB_TOKEN

I did not include the actual token in my source code or screenshots.

I ran the workflow manually from the main branch.

Workflow run #7 completed successfully in 56 seconds, and the Docker image was published to Docker Hub.

I also checked Docker Hub and confirmed that the latest image was available.

Docker image:

```text
waedrabah/studentcrud-docker-app:latest
```

### 7. Preparing the Production Configuration

I created a separate file called `docker-compose.prod.yml`.

This file allows me to use the Docker image published on Docker Hub instead of rebuilding the application on the remote server.

I kept the original `docker-compose.yml` file for local development.

I checked the production configuration using:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml config --quiet
```

The configuration check passed without errors, and I pushed the new file to GitHub.

## 🔐 Security During Deployment

I kept the database passwords in a private `.env` file.

I used GitHub Actions Secrets to protect my Docker Hub credentials.

I also checked my Dockerfile, `.dockerignore`, and application configuration before publishing the Docker image.

## 💡 What I Learned from Assignment #3

During this assignment, I learned how to work with a remote Ubuntu environment and install Docker on it.

I also learned that building a Docker image and running it do not have to happen on the same machine.

Using GitHub Actions helped me solve a problem that I could not solve easily with my local internet connection.

I learned how to publish a Docker image to Docker Hub and prepare a separate Docker Compose configuration for deployment.

## 📸 Deployment Documentation

I saved screenshots of the server setup, Docker installation, GitHub repository cloning, build errors, GitHub Actions workflow, and Docker Hub image.

The screenshots are organized in:

`docs/screenshots/`

## Deployment Status

The Docker image has been successfully built and published to Docker Hub.

The production configuration has also been prepared and uploaded to GitHub.

Running the containers on the remote server and verifying the public application URL are still pending.