# Docker: Study Notes, Parts 1 and 2

Fundamentals: Images, Containers, Dockerfile, Docker Hub, Compose, Networking, Volumes and Multi-Stage Builds

## Contents

- [Important Docker Commands](#important-docker-commands)
- [1. Introduction](#1-introduction)
- [2. The Problem Docker Solves](#2-the-problem-docker-solves)
- [3. Core Concepts and Architecture](#3-core-concepts-and-architecture)
- [4. Installation and Verification](#4-installation-and-verification)
- [5. Running Your First Container](#5-running-your-first-container)
- [6. Images vs Containers](#6-images-vs-containers)
- [7. Essential Docker CLI Commands](#7-essential-docker-cli-commands)
- [8. Using Ready-Made Images from Docker Hub](#8-using-ready-made-images-from-docker-hub)
- [9. Port Mapping](#9-port-mapping)
- [10. Environment Variables](#10-environment-variables)
- [11. Dockerizing a Node.js Application](#11-dockerizing-a-nodejs-application)
- [12. Choosing a Better Base Image](#12-choosing-a-better-base-image)
- [13. Layer Caching](#13-layer-caching)
- [14. Publishing an Image to Docker Hub](#14-publishing-an-image-to-docker-hub)
- [15. Docker Compose](#15-docker-compose)
- [16. Troubleshooting Guide](#16-troubleshooting-guide)
- [17. Quick Revision](#17-quick-revision)

**Part 2**

- [18. Docker Networking](#18-docker-networking)
- [19. Volume Mounting](#19-volume-mounting)
- [20. Efficient Layer Caching](#20-efficient-layer-caching)
- [21. Multi-Stage Builds](#21-multi-stage-builds)

## Important Docker Commands

A quick reference of every key command used in these notes. The last column points to the section with the full explanation.

### Containers

| Command | What it does | See |
|---|---|---|
| `docker` | Lists all Docker commands (confirms Docker is installed) | Sec. 4 |
| `docker -v` | Shows the installed Docker version | Sec. 4 |
| `docker run -it <image>` | Creates and starts a new container, interactively | Sec. 5 |
| `docker run -it -p <host>:<container> <image>` | Runs a container and publishes a port to your machine | Sec. 9 |
| `docker run -it -e KEY=value <image>` | Runs a container with an environment variable | Sec. 10 |
| `docker container ls` | Lists running containers | Sec. 7 |
| `docker container ls -a` | Lists all containers, including stopped ones | Sec. 7 |
| `docker start <name\|id>` | Starts an existing stopped container | Sec. 7 |
| `docker stop <name\|id>` | Stops a running container | Sec. 7 |
| `docker exec <container> <cmd>` | Runs one command inside a running container | Sec. 7 |
| `docker exec -it <container> bash` | Opens an interactive shell inside a running container | Sec. 7 |
| `docker rm <container>` | [Added] Deletes a stopped container | Sec. 7 |
| `docker logs <container>` | [Added] Shows a container's output | Sec. 7 |

### Images and Docker Hub

| Command | What it does | See |
|---|---|---|
| `docker images`  or  `docker image ls` | Lists images stored on your machine | Sec. 7 |
| `docker pull <image>` | [Added] Downloads an image without running it | Sec. 7 |
| `docker build -t <name> .` | Builds an image from the Dockerfile in the current folder | Sec. 11 |
| `docker rmi <image>` | [Added] Deletes an image | Sec. 7 |
| `docker login` | Signs in to Docker Hub from the CLI | Sec. 14 |
| `docker build -t <user>/<repo> .` | Builds an image named for your Docker Hub repository | Sec. 14 |
| `docker push <user>/<repo>` | Publishes the image to Docker Hub | Sec. 14 |

### Docker Compose

| Command | What it does | See |
|---|---|---|
| `docker compose up` | Creates and starts all services in the Compose file (foreground) | Sec. 15 |
| `docker compose up -d` | Same, but in the background (detached) | Sec. 15 |
| `docker compose down` | Stops and removes everything the Compose file created | Sec. 15 |

### Install and Uninstall Docker (Ubuntu)

> [!NOTE]
> **ADDED NOTE: Scope**
>
> These steps install **Docker Engine** from Docker's official apt repository on 64-bit Ubuntu (22.04, 24.04, 26.04 or 26.10), as listed in Docker's documentation in December 2026. On macOS and Windows you install Docker Desktop with its installer instead (Section 4).

#### Install

```bash
# 1. Remove unofficial packages that conflict (apt may say none exist)
sudo apt remove $(dpkg --get-selections docker.io docker-compose \
  docker-compose-v2 docker-doc docker-buildx podman-docker \
  containerd runc | cut -f1)

# 2. Add Docker's official GPG key
sudo apt update
sudo apt install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 3. Add Docker's apt repository
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt update

# 4. Install Docker Engine, CLI, containerd, Buildx and Compose
sudo apt install docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin

# 5. Verify the installation
sudo systemctl status docker
sudo systemctl start docker      # only if it is not running
sudo docker run hello-world
```

#### Run Docker without sudo (optional)

```bash
sudo groupadd docker             # the group usually exists already
sudo usermod -aG docker $USER
newgrp docker                    # or log out and log back in
docker run hello-world
```

Members of the `docker` group have root-level privileges on the machine, so add only users you trust.

#### Quick alternative (development machines only)

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

Docker's convenience script installs the latest stable release without asking for confirmation and is not recommended for production. Read the script first, or preview it with `sudo sh ./get-docker.sh --dry-run`.

#### Uninstall

```bash
# 1. Remove Docker Engine, CLI, containerd, Buildx and Compose
sudo apt purge docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin docker-ce-rootless-extras

# 2. Delete ALL images, containers and volumes (cannot be undone)
sudo rm -rf /var/lib/docker
sudo rm -rf /var/lib/containerd

# 3. Remove the apt source list and the keyring
sudo rm /etc/apt/sources.list.d/docker.sources
sudo rm /etc/apt/keyrings/docker.asc
```

> [!WARNING]
> **WARNING: Step 2 deletes your data**
>
> Uninstalling the packages does not remove your images, containers or volumes. Step 2 deletes them permanently. Skip it if you want to keep that data, and note that any configuration files you edited must be deleted by hand.

[⬆ Back to Contents](#contents)

## 1. Introduction

### 1.1 What is Docker?

Docker is a platform for packaging an application together with everything it needs to run (operating-system files, a runtime such as Node.js, libraries and configuration) into a portable unit called an **image**, and for running that image as an isolated process called a **container**. Because the image carries its own environment, it behaves the same way on a developer's laptop, a teammate's machine, a test server or a cloud virtual machine.

### 1.2 Why Docker matters

The speaker gives these reasons for learning Docker:

- Almost every open-source repository now uses Docker. If you contribute to open source and do not know Docker, it becomes a hurdle on your journey.
- The industry is moving toward microservice architectures and open-source tooling, and adoption of Docker keeps growing.
- It is a must-have skill whether you are a developer, a DevOps engineer or a full-stack engineer.

[⬆ Back to Contents](#contents)

## 2. The Problem Docker Solves

### 2.1 The scenario

Imagine a developer working on a project on their own machine. Their setup is shown below, and the project runs perfectly.

| Tool | Original developer | New teammate (example) |
|---|---|---|
| Operating system | Windows (running WSL) | macOS |
| Node.js | Version 16 (older) | Latest, e.g. 20 or 21 |
| MongoDB | Version 5 | Whatever the latest version is |
| Redis | Version 6 | Whatever the latest version is |

Problems start the moment a second developer joins and tries to run the same project.

### 2.2 The six problems

1. **Manual setup.** The new developer clones the repository, but someone must tell them every tool to install, and nobody remembers every service running on their own machine.
2. **Version mismatch.** The newcomer installs the latest versions, while the project was built against older ones. The application is very likely to throw errors on the first run. The environments are different, and that is the cause.
3. **Downgrading is not always possible.** The newcomer can be told to install Node 16 and MongoDB 5, but if a tool is specific to one operating system, a local setup may be impossible on another.
4. **Environments are hard to replicate.** When several environments exist, copying one exactly to another is difficult. This is the core problem Docker solves.
5. **The pain repeats on the cloud.** On AWS, DigitalOcean or any rented server the whole configuration must be repeated, with no guarantee the app runs first time. With auto-scaling, every new machine needs the same work.
6. **Communication does not scale.** In a company, you cannot tell every person about every environment detail, so repeatedly re-creating environments by hand is not practical.

### 2.3 The Docker approach

Docker introduces the idea of a **container**. You describe the environment once (which operating-system base, which tools, which Node.js and database versions, which configuration) and Docker bundles it. That bundle can be shared with the team and with the cloud, and many copies can be created. Wherever it runs, whether Windows, macOS or Linux, you get the same environment.

| Aspect | Without Docker | With Docker |
|---|---|---|
| New developer setup | Install and configure every tool by hand | Pull one image and run it |
| Version consistency | Depends on what each person installed | Identical, fixed in the image |
| Cloud deployment | Repeat the setup on every server | Run the same image on the server |
| Auto-scaling | Configure each new machine | Start more containers from the same image |
| Documentation burden | Long setup guides that go stale | The Dockerfile is the setup guide |

The speaker also notes that containers are very **lightweight**: you can build them quickly, destroy them, and deploy them to the cloud with ease.

### 2.4 Containers are not virtual machines

> [!IMPORTANT]
> **CORRECTION: Shared kernel**
>
> The video says every container has "its own operating system". More precisely, a container has its own filesystem (the user-space files of an OS such as Ubuntu), its own processes and its own network view, but it **shares the kernel of the host machine**. This is the main difference from a virtual machine, and the reason containers start fast and use little memory.

**[Added]** On macOS and Windows, Docker Desktop runs containers inside a lightweight Linux virtual machine, because containers need a Linux kernel.

[⬆ Back to Contents](#contents)

## 3. Core Concepts and Architecture

### 3.1 The building blocks

| Term | What it is |
|---|---|
| Docker CLI | The command-line interface. CLI stands for Command Line Interface, and it is how you talk to Docker by typing commands. |
| Docker daemon | The background process that does the real work: pulling images, building images, and creating, starting and stopping containers. The CLI sends your commands to it. |
| Docker Desktop | A graphical interface that shows the state of your machine: your images and containers. The speaker uses it only for visualisation. |
| Docker Hub | An online registry of public images. It is to images what GitHub is to code repositories. |
| Image | A read-only template: operating-system base, tools, configuration and optionally your code. |
| Container | A running instance of an image, isolated from other containers and from the host. |
| Dockerfile | A text file of instructions for building an image. |
| Docker Compose | A tool for defining and running several containers from one YAML file. |

### 3.2 What happens when you run a command

1. You type a command in the CLI, for example `docker run -it ubuntu`.
2. The CLI sends the request to the Docker daemon.
3. The daemon checks whether the image already exists on your machine.
4. If it does, it reuses it. If not, it downloads (pulls) it from Docker Hub.
5. The daemon creates a new container from the image and starts it.
6. With `-it`, your terminal is attached to the container so you can interact with it.

> [!IMPORTANT]
> **KEY POINT**
>
> Because Docker Desktop is only a viewer, on cloud servers (where there is no Desktop) you use the CLI alone. For example, `docker container ls` tells you which containers are running.

[⬆ Back to Contents](#contents)

## 4. Installation and Verification

### 4.1 Installing

1. Open the official Docker download page and choose the installer for your operating system (the video shows macOS and Windows options).
2. Run the installer. It includes **both** the Docker CLI and the Docker Desktop GUI, so there is nothing else to install.
3. Start Docker Desktop. Its Docker engine starts, and the dashboard initially shows **no containers and no images**.

### 4.2 Verifying

Open a normal terminal and run the commands below. The first prints the list of available commands, which confirms Docker is installed. The second prints the version.

**TERMINAL**

```bash
docker
docker -v
```

The version number shown in the video is garbled in the transcript, so it is not recorded here.

> [!NOTE]
> **ADDED NOTE: If the CLI cannot connect**
>
> **[Added]** If you see an error such as "Cannot connect to the Docker daemon", the daemon is not running. Start Docker Desktop (or start the Docker service on a Linux server) and try again. On Ubuntu, the install and uninstall commands for Docker Engine are in the command section at the start of this document.

[⬆ Back to Contents](#contents)

## 5. Running Your First Container

### 5.1 The command

**TERMINAL**

```bash
docker run -it ubuntu
```

This tells Docker: run a container for me, interactively, using the `ubuntu` image (an Ubuntu operating system). The first time, you will see a message that the image cannot be found locally. Docker then downloads it from Docker Hub. Do not worry about size: images like this are lightweight.

### 5.2 What you observe

- In Docker Desktop, the Images tab now lists an `ubuntu` image, and the Containers tab lists a running container with a randomly generated name.
- The terminal prompt changes to something like **root@&lt;container-id&gt;**. This means every command you now type runs **inside the container**, not on your own machine. The ID in the prompt matches the ID shown in Docker Desktop.
- Commands such as `ls` and `whoami` work, but `node` gives "command not found", because Node.js is not installed in this Ubuntu image.
- Pressing `Ctrl+D` exits the shell, and the container stops.
- Running the same command again is much faster, because the image is already downloaded. Docker reuses it and creates a **new** container.

If your prompt shows your own username and machine name, you are on your own machine. If it shows `root` followed by a hexadecimal ID, you are inside a container.

### 5.3 Isolation demonstration

To prove that containers are isolated from each other, the speaker does the following:

1. Stop and delete the existing containers.
2. Open two terminal windows and run `docker run -it ubuntu` in each. This creates two separate containers from the same image, each with a different ID.
3. In the first terminal, create a directory with `mkdir data1` and list files with `ls`. The directory is there.
4. In the second terminal, run `ls`. The directory does **not** exist.

The only thing shared by the two containers is the image they were created from. Anything you create, download or upload inside one container is invisible to the others and to your host machine. (Sharing data deliberately is done with volumes, covered in Part 2.)

[⬆ Back to Contents](#contents)

## 6. Images vs Containers

The speaker's analogy: your laptop has an operating system running on a real machine. An image behaves like an operating system, and containers are the "machines" on which it runs. You can create several containers and run the same image in each. Two laptops both running Windows have the same OS and receive the same updates, but each has its own private data. Likewise, two containers from one image are identical in setup and separate in data.

### 6.1 Custom images

In real development you build **custom images**. For example, an image that contains Ubuntu, Node.js, MongoDB and Redis, all configured the way your project needs. You give it a name, publish it to Docker Hub, and tell developers to run containers from it. All the configuration inside is yours. The same image can be used on cloud servers.

[⬆ Back to Contents](#contents)

## 7. Essential Docker CLI Commands

The full list is in the quick reference at the start of this document. This section explains the commands you will use every day: listing, starting, stopping and entering containers, and listing images.

### 7.1 Container names and IDs

Every container has a unique ID and a name (a random one is assigned if you do not choose). You can use either in commands. You do not need the whole long ID: the first few characters are enough, as long as they are unique.

### 7.2 Start, stop and run are different

- `docker run` always spins up a **brand-new** container from an image.
- `docker start` brings back a container that already exists but is stopped.
- `docker stop` stops it. If a stop seems to hang, retry it or stop the container from Docker Desktop.

### 7.3 exec and the -it flags

`docker exec <container> ls` runs `ls` inside the container, prints the result, and immediately returns you to your own terminal. To stay inside the container, add `-it` and run a shell:

**TERMINAL**

```bash
docker exec -it <container-id> bash
```

The flag `-it` is short for `-i` (interactive) plus `-t` (a pseudo-terminal). In the speaker's words, it connects your terminal to the terminal inside the container and does not disconnect. Once inside, you can run `ls`, `mkdir`, `cd` and so on. The same `-it` flag is used with `docker run`.

> [!NOTE]
> **ADDED NOTE: Commands the video did not cover**
>
> **[Added]** These four are used constantly:
>
> - `docker pull <image>` downloads an image without running it.
> - `docker rm <container>` deletes a stopped container.
> - `docker rmi <image>` deletes an image.
> - `docker logs <container>` shows a container's output.

[⬆ Back to Contents](#contents)

## 8. Using Ready-Made Images from Docker Hub

### 8.1 Browsing Docker Hub

Docker Hub (hub.docker.com) lists thousands of images you can use directly, such as `nginx`, `alpine`, `busybox`, `python`, `postgres` and `node`. Instead of installing a tool by hand inside an Ubuntu container, you can run an image that already contains it.

### 8.2 Example: the Node.js image

**TERMINAL**

```bash
docker run -it node
```

Docker first pulls the `node` image, which is heavier than Ubuntu because Node.js is pre-installed. It then starts a container and drops you straight into the Node REPL (an interactive prompt):

**INSIDE THE NODE REPL**

```javascript
console.log("Hello in Docker")
process.version
```

In the video, `process.version` reported **v21** inside the container, while the host machine itself had **v18**. Listing containers from a second terminal shows the Node container running. This proves the container's Node.js is independent of the one on your machine, and the Ubuntu container still has no Node at all.

### 8.3 No local installation needed

The same idea applies to databases. To run PostgreSQL you can use the `postgres` image, and nothing has to be installed on your own machine. Everything stays inside containers.

### 8.4 Official and verified images

Docker Hub marks **Docker Official Images** and **Verified Publisher** images. Third-party images should be treated with caution: they may contain viruses or malware. It is good practice to use only official and verified-publisher images.

### 8.5 Self-hosting products with their images

When a company builds a product, it often publishes an image for it. The speaker uses Cal.com as the example: its documentation gives a Docker command that starts the whole application on your own server, with the database, Redis and everything else already set up. This is why self-hosting becomes easy, and it ties back to the original problem of replicating environments.

[⬆ Back to Contents](#contents)

## 9. Port Mapping

### 9.1 Why it is needed

Suppose a Node.js server runs inside a container and listens on port 8000. Containers are isolated, so that port exists only **inside** the container. If you open `http://localhost:8000` in your browser or Postman, the request fails: "this site cannot be reached" or "connection refused". To reach the server you must **expose** the port, which is called port mapping or publishing a port.

### 9.2 Syntax

**TERMINAL**

```bash
docker run -it -p <host_port>:<container_port> <image>
```

The first number is the port on **your machine** (the host), and the second is the port **inside the container**. Docker forwards traffic from the first to the second.

| Command | Effect |
|---|---|
| `docker run -it -p 8000:8000 my-node-app` | Container port 8000 is reachable at `localhost:8000`. |
| `docker run -it -p 6000:9000 my-node-app` | The app still listens on 9000 inside the container, but you reach it at `localhost:6000`. `localhost:9000` will not work. |
| `docker run -it -p 8025:8025 -p 1025:1025 mailhog/mailhog` | Several ports at once: repeat `-p` for each mapping. |

### 9.3 The speaker's demonstrations

- A small Node server printed "Server running at port 9000", yet `localhost:9000` failed until the port was mapped. After mapping, a Postman GET request returned "Hello from Docker".
- Remapping to a different host port showed that the app still ran on 9000 inside but responded only on the new host port. Without any mapping, neither port worked.
- Rule of thumb: whenever you run a service in a container, map its ports.

> [!IMPORTANT]
> **CORRECTION: Order of the numbers**
>
> The transcript garbles the mapping. Docker's format is always **host:container**. The video's demonstration (app on container port 9000, reached on host port 6000) corresponds to `-p 6000:9000`.

> [!IMPORTANT]
> **CORRECTION: Why MailHog "failed"**
>
> MailHog is an email-testing server. The speaker's first MailHog attempt showed an "invalid response" error even with port 1025 mapped. That is expected: **1025 is MailHog's SMTP port**, which does not speak HTTP, so a browser cannot read it. The MailHog web interface is on **8025**. This is why the speaker's later reference command maps both 8025 and 1025.

[⬆ Back to Contents](#contents)

## 10. Environment Variables

To pass configuration into a container, use `-e` followed by `KEY=value`. Repeat `-e` for several variables.

**TERMINAL**

```bash
docker run -it -e PORT=4000 -p 4000:4000 my-node-app

# several variables
docker run -it -e KEY1=value1 -e KEY2=value2 <image>
```

If the application reads `process.env.PORT`, its value is now 4000, so the server listens on 4000. That is why the port mapping is also 4000, and you must call `localhost:4000`. The speaker also pointed out that many images document their own environment variables in their Docker Hub README, for example a flag that toggles logging, which you set with `-e` in exactly the same way.

Use environment variables whenever you want to give a container extra data or settings without rebuilding the image.

[⬆ Back to Contents](#contents)

## 11. Dockerizing a Node.js Application

**Dockerizing** (also called containerising) means packaging your application into an image, so anyone can run it as a container. The speaker assumes you know basic Node.js. For a clean start, he first deleted all containers and images.

### 11.1 Step 1: create a simple Express server

**TERMINAL**

```bash
mkdir docker-node
cd docker-node
npm init -y
npm install express
```

The video presses Enter through the `npm init` prompts, which creates `package.json` (`-y` does the same). Installing Express adds the `node_modules` folder and `package-lock.json`. Then create `main.js`:

**MAIN.JS**

```javascript
const express = require("express");
const app = express();

const PORT = process.env.PORT || 8000;  // env var, default 8000

app.get("/", (req, res) => {
  return res.json({ message: "Hey, I am running in a container" });
});

app.listen(PORT, () => console.log("Server started on port " + PORT));
```

The response message is arbitrary. The important design choice is the port: if the `PORT` environment variable is not provided, the app falls back to 8000.

### 11.2 Step 2: write the Dockerfile

Create a file named exactly **Dockerfile**: capital D, and no file extension. It holds the instructions that tell Docker how to build your image. The speaker builds it up in stages: choose a base image, install Node.js, copy the code, install dependencies, and define the start command.

> [!NOTE]
> **RECONSTRUCTED: Install commands were pasted off-screen**
>
> The speaker copied the Node.js installation commands from a web article and promised them in the video description, so the transcript does not contain them. The Dockerfile below is a typical equivalent that follows the structure he described. The NodeSource script targets Node 18 as in the video, but see Section 12: Node 18 is end-of-life, and the official `node` image is a much better approach.

**DOCKERFILE (UBUNTU BASE, AS BUILT IN THE VIDEO)**

```dockerfile
# 1. Base image: the OS layer
FROM ubuntu

# 2. Install curl and Node.js
RUN apt-get update
RUN apt-get install -y curl
RUN curl -sL https://deb.nodesource.com/setup_18.x | bash -
RUN apt-get update
RUN apt-get install -y nodejs

# 3. Copy project files into the image (not node_modules)
COPY package.json package.json
COPY package-lock.json package-lock.json
COPY main.js main.js

# 4. Install the dependencies inside the image
RUN npm install

# 5. Command to run when a container starts
ENTRYPOINT ["node", "main.js"]
```

#### What each instruction does

| Instruction | Meaning |
|---|---|
| `FROM` | Chooses the base image, the first layer. The OS here is Ubuntu, pulled from Docker Hub if it is not already local. |
| `RUN` | Runs a command at build time inside the image, for example installing software. It happens when the image is built, not when a container starts. |
| `COPY source dest` | Copies a file from your project folder into the image. The destination name can differ (for example `main.js` to `index.js`), but keeping the same name is good practice. `node_modules` is deliberately not copied, because `npm install` recreates it inside the image. |
| `ENTRYPOINT` | The entry-point command: it runs whenever a container is started from this image. |

### 11.3 Step 3: build the image

**TERMINAL**

```bash
docker build -t my-node-app .
```

- `-t` gives the image a name (a tag). Choose any name you like.
- The final `.` is the build context: the folder that contains the Dockerfile and the files to copy.
- Docker executes the Dockerfile line by line, and you can watch each step. All of this happens once, when you build.
- The result is a **local** image. `docker images` lists it. It is not yet on Docker Hub, so only your machine can use it.

### 11.4 Step 4: run the container

**TERMINAL**

```bash
docker run -it -p 8000:8000 my-node-app
```

Without `-p`, the log says "Server started on port 8000", but Postman cannot reach it. The speaker forgot the mapping in his first attempt, and that is a very common mistake. With the mapping, a GET request to `localhost:8000` returns the JSON message from `main.js`.

To pass a different port, add the environment variable, then map the same port:

**TERMINAL**

```bash
docker run -it -e PORT=4000 -p 4000:4000 my-node-app
```

### 11.5 Step 5: look inside the running container

Keep the container running, open a second terminal, and use the first few characters of the container ID:

**SECOND TERMINAL**

```bash
docker exec -it <container-id> bash
ls          # main.js  node_modules  package-lock.json  package.json
cat main.js # shows exactly the code you copied
```

You are now looking at the filesystem of the image, with the code that the `COPY` lines placed there.

[⬆ Back to Contents](#contents)

## 12. Choosing a Better Base Image

Installing Node.js by hand on Ubuntu was only to show how images are built. Docker Hub already has an official `node` image with Node.js installed. Using it as the base removes the whole installation block:

**DOCKERFILE (RECOMMENDED)**

```dockerfile
FROM node:26

COPY package.json package.json
COPY package-lock.json package-lock.json
RUN npm install
COPY main.js main.js

ENTRYPOINT ["node", "main.js"]
```

The lesson from the video: **always choose your base image carefully**. If a ready-made image already contains what you need, use it instead of installing things manually on a bare OS.

### 12.1 Pin a supported Node.js version

**[Added]** A plain `FROM node` means the `latest` tag. That is why the video's container reported v21, an odd-numbered release that was short-lived and already end-of-life by June 2024. For anything you keep, pin a tag for a supported LTS (long-term support) release. As of December 2026, Node 18 (end-of-life 30 April 2025) and Node 20 (30 April 2026) are no longer supported. The supported lines are:

| Node.js line | Status | End-of-life |
|---|---|---|
| 22 | Maintenance LTS | 30 April 2027 |
| 24 | Maintenance LTS (since 20 October 2026) | 30 April 2028 |
| 26 | LTS (promoted in October 2026) | 30 April 2029 |

> [!NOTE]
> **ADDED NOTE: Verified in December 2026**
>
> Dates come from the Node.js release schedule and endoflife.date. The Docker Hub `node` page lists the tags that actually exist, so confirm that `node:26` (or another tag you prefer) is available before pinning it. The video used Node 18 because it was current when recorded.

[⬆ Back to Contents](#contents)

## 13. Layer Caching

### 13.1 The idea

Every instruction in a Dockerfile creates a **layer**. When you rebuild, Docker looks at each instruction in order. For every layer that has not changed, it reuses the cached result, so the build is very fast. As soon as one instruction's inputs change, Docker re-runs that instruction **and every instruction after it**.

### 13.2 The demonstration

- Rebuilding without changing anything finishes almost instantly. Every step is reported as cached, and nothing is re-run.
- After editing `main.js` (for instance changing the message to "container v2"), the build reuses the cache for all layers above the `COPY main.js` line, and re-runs only from that line downward.

### 13.3 The ordering rule

> [!IMPORTANT]
> **KEY POINT: Rule**
>
> Put instructions that rarely change near the **top**, and those that change often near the **bottom**.

Your dependencies (`package.json`) change rarely, while your source code (`main.js`) changes constantly. So install dependencies first, and copy the source afterwards.

**BAD ORDER: EVERY CODE EDIT RE-RUNS NPM INSTALL**

```dockerfile
COPY package.json package.json
COPY package-lock.json package-lock.json
COPY main.js main.js
RUN npm install
```

**GOOD ORDER: NPM INSTALL STAYS CACHED UNTIL PACKAGE FILES CHANGE**

```dockerfile
COPY package.json package.json
COPY package-lock.json package-lock.json
RUN npm install
COPY main.js main.js
```

| What you change | Bad order re-runs | Good order re-runs |
|---|---|---|
| Only `main.js` | `COPY main.js` and `npm install` | Only `COPY main.js` |
| `package.json` | Everything from the package copy onward | Everything from the package copy onward (this is correct, because dependencies really changed) |

Multi-stage builds are covered in Section 21.

[⬆ Back to Contents](#contents)

## 14. Publishing an Image to Docker Hub

So far the image lives only on your machine. Publishing it to Docker Hub lets other developers and servers use it.

1. **Create a free account** at hub.docker.com, just as you would create a GitHub account.
2. **Create a repository** in Docker Hub: choose a name (for example `my-node-app`) and set it to **Public**. It starts empty.
3. **Build the image with the right name.** The name must be `<your-username>/<repo-name>`: `docker build -t <your-username>/my-node-app .`
4. **Log in from the CLI** with `docker login`. Use your Docker username and password (an access token from your Docker Hub settings also works). Without this, the push fails.
5. **Push the image:** `docker push <your-username>/my-node-app`
6. **Verify**: refresh the repository page in Docker Hub. The image is there and public.

### 14.1 Using a published image

Anyone can now run your application on any machine, or deploy it anywhere:

**TERMINAL**

```bash
docker run -it -e PORT=5000 -p 5000:5000 <your-username>/my-node-app
```

They do not need your code, they do not need to ask which Node.js version you used, and nothing needs to be installed by hand. They only need Docker. That is the whole promise of Docker, achieved in a few commands.

[⬆ Back to Contents](#contents)

## 15. Docker Compose

### 15.1 The problem

Real development rarely uses a single container. If you contribute to an open-source project such as Cal.com, you may need to run a PostgreSQL container (exposing port 5432), a Redis container (port 6379), and a MailHog container. Each has its own image, its own port mappings and its own environment variables. Running separate `docker run` commands for each is tedious and error-prone, and you would have to keep track of which containers a project needs.

### 15.2 The solution

**Docker Compose** lets you describe all the services in one YAML file and manage them with a single command: create, start, stop and destroy. The speaker calls it by far the most used tool in open-source contribution. In most repositories you simply find a Compose file, run it, and everything is set up for you.

### 15.3 A Compose file

The speaker creates a file in the project folder, defines a Postgres service with its image, port mapping and environment variables, then adds a Redis service the same way. The values below are illustrative.

**DOCKER-COMPOSE.YML**

```yaml
services:
  postgres:
    image: postgres
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: mydb

  redis:
    image: redis
    ports:
      - "6379:6379"
```

| Key | Meaning |
|---|---|
| `services` | The list of containers to run. Each key under it (`postgres`, `redis`) is a service name you choose. |
| `image` | Which image to use, pulled from Docker Hub if missing. |
| `ports` | Port mappings, written `"host:container"` exactly as with `-p`. |
| `environment` | Environment variables, as with `-e`. |

The default ports are 5432 for Postgres and 6379 for Redis. The speaker first said "6372", then corrected it to 6379 after checking the Redis documentation.

### 15.4 Running it

| Command | Effect |
|---|---|
| `docker compose up` | Pulls images if needed, creates and starts all services in the foreground. Press `Ctrl+C` to stop the containers. |
| `docker compose up -d` | Same, but detached: services run in the background and your terminal is free. |
| `docker compose down` | Stops and removes everything that was created. |

With a single command, a complete infrastructure of two containers is created, with ports and environment variables set exactly as declared, and your application can then use them. The speaker saw a "permission denied" error and prefixed the command with `sudo`. (On Linux, adding your user to the `docker` group is the longer-term fix. He says Windows users should not have this problem.)

### 15.5 A real-world example

Cal.com's repository, a large monorepo, contains a Compose file under its Prisma package. It runs Postgres 13, maps host port **5450** to container port **5432**, sets a restart policy of "always", passes environment variables, and has a health check that reports when Postgres is ready. Volume mapping was deferred to Part 2. To use any open-source project's infrastructure, find its Compose file and run it.

> [!IMPORTANT]
> **CORRECTION: The version line is obsolete**
>
> The video's Compose file starts with `version: "3.8"`. According to the Docker documentation, the top-level `version` property is now **obsolete**: it is informational only, Compose ignores it, and you get a warning if it is present. Just leave it out, as in the example above.

> [!NOTE]
> **ADDED NOTE: Two small notes**
>
> **[Added]** The command is now written `docker compose` (with a space), which is the current Compose plugin. The older standalone `docker-compose` spelling is the previous generation. Docker's documentation prefers the file name `compose.yaml`, but `docker-compose.yml` is still supported.
>
> **[Added]** Data written only inside a container's own filesystem is lost when the container is removed, for example by `docker compose down`. Volumes (Part 2) solve this.

[⬆ Back to Contents](#contents)

## 16. Troubleshooting Guide

These are the problems that came up in the video, with a few common extras.

| Symptom | Cause | Fix |
|---|---|---|
| "Unable to find image locally" on the first run | Normal: the image is not downloaded yet | Wait; Docker pulls it from Docker Hub automatically |
| Server logs "started" but the browser or Postman cannot connect | No port mapping | Add `-p host:container` |
| MailHog on 1025 shows "invalid response" | 1025 is SMTP, not HTTP | Open the web UI on 8025 [Correction] |
| `Ctrl+C` does not stop the container | Stop signal takes long or is ignored | In another terminal run `docker stop <id>`, or stop it in Docker Desktop |
| "Permission denied" with `docker compose up` | User may lack access to the Docker socket | Use `sudo`, or add your user to the `docker` group on Linux |
| `docker push` fails or is denied | Not logged in, or the image name does not start with your username | `docker login`, then rebuild as `<username>/<repo>` |
| "Cannot connect to the Docker daemon" | The daemon is not running | Start Docker Desktop or the Docker service [Added] |

[⬆ Back to Contents](#contents)

## 17. Quick Revision

### 17.1 Self-test

**Q1. What core problem does Docker solve?**

It makes environments reproducible: the same OS base, tool versions and configuration run identically on every developer machine, test server and cloud instance, instead of being set up by hand each time.

**Q2. What is the difference between an image and a container?**

An image is a read-only template. A container is a running, isolated instance created from an image. One image can produce many containers, each with its own data.

**Q3. Why is a server inside a container unreachable on localhost, and how do you fix it?**

The container is isolated, so its ports are not visible to the host. Publish the port with `-p host:container`, for example `-p 6000:9000`.

**Q4. What is the difference between RUN and ENTRYPOINT?**

`RUN` executes during the image build. `ENTRYPOINT` defines the command executed each time a container starts.

**Q5. Why copy package.json and run npm install before copying the source?**

Layer caching: dependencies change rarely, so that layer stays cached while frequently edited source files are copied afterwards, which avoids reinstalling dependencies on every code change.

**Q6. What are the steps to publish an image?**

Create a Docker Hub account and repository, build the image as `<username>/<repo>`, run `docker login`, then `docker push`.

**Q7. What do docker compose up -d and docker compose down do?**

`up -d` starts all services in the file in the background. `down` stops and removes them.

[⬆ Back to Contents](#contents)

## 18. Docker Networking

A network driver decides how a container connects to other containers, the host and the internet. Docker creates three networks by default: `bridge`, `host` and `none`.

| Network | What it does | Need `-p`? |
|---|---|---|
| `bridge` (default) | Container gets its own IP address on a private network and can reach the internet | Yes, to reach it from the host |
| `host` | Container shares the host's network, with no separate IP address | No (`-p` is ignored) |
| `none` | No external networking, only loopback | Not applicable |

```bash
docker network ls                      # list networks
docker network inspect bridge          # show connected containers and IPs
docker run -it --network host busybox  # host mode
docker run -it --network none busybox  # no network
```

> [!NOTE]
> Host networking works on Linux. On Docker Desktop it needs version 4.34 or later, and you must turn on **Enable host networking** under Settings > Resources > Network.

### Custom bridge network

Containers on the same user-defined network can reach each other **by name**. The default `bridge` network does not offer this. Use names, because container IP addresses can change.

```bash
docker network create --driver bridge my-net

# Terminal 1
docker run -it --name app1 --network my-net ubuntu

# Terminal 2
docker run -it --name app2 --network my-net busybox
ping app1          # run inside app2
```

[⬆ Back to Contents](#contents)

## 19. Volume Mounting

Data written inside a container survives a stop, but is **lost when the container is removed**. A mount keeps the data outside the container.

| Type | Stored in | Common use |
|---|---|---|
| Bind mount | A folder you choose on the host | Local development |
| Named volume | A storage area managed by Docker | Databases and persistent app data |

**Bind mount** (`host_path:container_path`):

```bash
docker run -it -v "$(pwd)/test-folder:/home/abc" ubuntu
```

Changes appear on both sides. The container can modify and delete files in that folder, so mount only what it needs.

**Named volume:**

```bash
docker volume create my_volume
docker run -it --mount source=my_volume,target=/home/data ubuntu
docker volume ls
docker volume inspect my_volume
docker volume rm my_volume     # deletes the data
```

[⬆ Back to Contents](#contents)

## 20. Efficient Layer Caching

When one layer changes, Docker rebuilds that layer and every layer after it (see Section 13). Copy the dependency files and install **before** copying the source code.

```dockerfile
FROM node:26
WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
ENTRYPOINT ["node", "main.js"]
```

- `WORKDIR /app` creates the folder if needed and runs the following instructions inside it.
- `COPY . .` copies the whole build context into the working directory.
- A `.dockerignore` file keeps unwanted files out of the image:

```text
node_modules
dist
.git
.env
```

[⬆ Back to Contents](#contents)

## 21. Multi-Stage Builds

A multi-stage build uses more than one `FROM`. One stage builds the application, and the final stage keeps only what is needed to run it. This gives a smaller image with fewer tools in it.

Example for a TypeScript app, assuming `typescript` is in `devDependencies`, the `build` script runs `tsc`, and the output folder is `dist`:

```dockerfile
# Stage 1: build
FROM node:26 AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: run
FROM node:26-slim AS runner
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
ENTRYPOINT ["node", "dist/main.js"]
```

`COPY --from=build` takes files from the first stage. Do not copy the whole `/app` folder: its `node_modules` still contains TypeScript and other development packages.

[⬆ Back to Contents](#contents)
