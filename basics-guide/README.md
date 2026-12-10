# Basics Guide - CEG3120

Reference guide for Git, Docker, and SSH operations 

---

## 1. Command Line Git

* **status**: Shows status of the local repository. This includes the number of local commits that have not been synced with the remote, a list of untracked files, and tracked files with modified changes.
  * *Example*: `git status`
* **log**: Displays the commit history for the current active branch.
  * *Example*: `git log`
* **clone**: Downloads an existing remote repository into a new local working directory.
  * *Example*: `git clone https://github.com/jigonzalezan/ceg3120f24-jigonzalezan.git`
* **remote**: Manages tracked remote repositories (view, add, or remove remote connections).
  * *Example*: `git remote -v`
* **add**: Adds file changes from the working directory to the staging area (index) for the next commit.
  * *Example*: `git add basics-guide/README.md`
* **rm**: Removes files from the working tree and index.
  * *Remove from tracking only (keep local file on disk)*: `git rm --cached filename.txt`
  * *Fully remove from tracking AND working directory*: `git rm filename.txt`
* **commit**: Captures a snapshot of the staged changes with a descriptive log message.
  * *Example*: `git commit -m "docs: add git commands section"`
* **push**: Uploads local branch commits to the remote repository branch.
  * *Example*: `git push origin dev`
* **pull**: Fetches updates from a remote repository branch and immediately merges them into the current active branch.
  * *Example*: `git pull origin main`
* **branch**: Lists, creates, or deletes local branches.
  * *Example*: `git branch dev`
* **checkout**: Switches branches or restores working tree files.
  * *Example*: `git checkout dev`
* **fetch**: Downloads objects and refs from another repository without merging changes into local branches.
  * *Example*: `git fetch origin`
* **merge**: Integrates changes from a specified branch into the current active branch.
  * *Example*: `git merge dev`
* **init**: Initializes a new Git repository.
  * *Initialize an existing local directory (non-bare)*: `git init`
  * *Create a bare repository (stores version history and objects only, with no working directory)*: `git init --bare project.git`

---

## 2. Git Files & Folders

### `.git` Folder
The `.git` folder is a hidden directory at the root of a Git repository that stores all tracking data, metadata, and object history for version control.
* **HEAD**: Reference file pointing to the currently checked-out branch or commit.
* **config**: Repository-specific settings file holding remote URLs, user details, and branch configurations.
* **hooks/**: Directory containing client-side or server-side scripts that run automatically on Git events (e.g., pre-commit, post-merge).
* **index**: Binary staging file acting as a cache between the working directory and repository history.
* **objects/**: Database storing all repository content as content-addressable objects (blobs, trees, commits, tags).
* **refs/**: References pointing to specific commit objects (local branches under `heads/`, remote tracking branches under `remotes/`, and `tags/`).

### `.gitignore` File
* **Location**: Located in the root directory of the repository (`/.gitignore`).
* **Purpose**: Specifies intentionally untracked file patterns (such as build outputs, secret environment files, or OS system files) that Git should ignore and never prompt to stage.

### `.github` Folder
The `.github` folder is located at the root of the repository and contains configuration files used by GitHub. GitHub looks for this folder to find files related to repository automation and other GitHub features.

* **workflows/**: Contains YAML files that define GitHub Actions workflows.
* **actions/**: Can contain custom actions used by workflows.
* *Example*: `.github/workflows/build.yml` can contain a workflow that automatically builds an application when changes are pushed to the repository.


---

## 3. Command Line Docker

* **ps**: Lists containers.
  * *View active (running) containers*: `docker ps`
  * *View all containers (active, stopped, exited)*: `docker ps -a`
* **images**: Displays all locally downloaded Docker images with their tags and sizes.
  * *Example*: `docker images`
* **run**: Creates and starts a new container instance from a specified image.
  * *Example*: `docker run -it -p 8080:80 --name my-web-server nginx`
  * *Flags*:
    * `-it`: Runs the container interactively with a pseudo-TTY terminal.
    * `-p`: Maps a host port to a container port.
    * `--name`: Assigns a custom name to the container.
    * `-d`: Runs the container in the background (detached mode).
      * *Example*: `docker run -d -p 8080:80 nginx`
    * `--restart`: Defines when Docker should automatically restart a container.
      * *Example*: `docker run -d --restart unless-stopped --name web-server nginx`
    * `-v`: Mounts a host directory or a Docker volume inside the container.
      * *Example*: `docker run -d -p 8080:80 -v "$(pwd)/website:/usr/share/nginx/html" nginx`
* **start**: Starts one or more stopped containers.
  * *Example*: `docker start my-web-server`
* **stop**: Gracefully stops one or more running containers.
  * *Example*: `docker stop my-web-server`
* **exec**: Executes a new command inside a running container.
  * *Example*: `docker exec -it my-web-server bash`
* **import**: Creates a container filesystem image from a specified tarball archive.
  * *Example*: `docker import rootfs.tar my-custom-image:latest`
* **export**: Exports a container's filesystem as a tar archive.
  * *Example*: `docker export my-web-server -o container_backup.tar`
* **kill**: Forcefully shuts down a running container immediately (`SIGKILL`).
  * *Example*: `docker kill my-web-server`
* **rm**: Removes containers or images from local storage.
  * *Removing a container*: `docker rm my-web-server`
  * *Removing an image*: `docker rmi nginx`
* **login**: Authenticates the user to DockerHub so images can be pushed or pulled from repositories that require authentication.
  * *Example*: `docker login -u ignaciooga`
  * **Personal Access Token (PAT)**: A token that can be used instead of the account password.
    1. Sign in to DockerHub.
    2. Go to Account Settings and select Personal Access Tokens.
    3. Select Generate new token.
    4. Give the token a name, set an expiration date, and select the required permissions.
    5. Generate the token and store it securely.
    6. Run `docker login -u ignaciooga` and enter the PAT when asked for a password.
  * A PAT should never be committed to a GitHub repository.
* **build**: Builds a Docker image using the instructions in a Dockerfile.
  * *Example*: `docker build -t ignaciooga/ceg3120-site:latest .`
  * `-t` assigns a name and tag to the image.
  * `.` specifies the current directory as the build context.
* **pull**: Downloads an image from a remote container registry to the local system. If no tag is specified, Docker uses `latest` by default.
  * *Example*: `docker pull ignaciooga/ceg3120-site:latest`
* **push**: Uploads a local image to a remote container registry. The image must have the correct repository name and tag, and the user must have permission to push it.
  * *Example*: `docker push ignaciooga/ceg3120-site:latest`

---

## 4. SSH Guides

### Setting up SSH Authentication to GitHub Repositories
1. **Create SSH Key Pair**: Open terminal and run `ssh-keygen -t ed25519 -C "your_email@example.com"`, then follow the prompts.
2. **Setup Public Key on GitHub**: Copy the public key output (`cat ~/.ssh/id_ed25519.pub`), then go to **GitHub > Settings > SSH and GPG keys > New SSH Key** and paste it.
3. **Get SSH URI for Cloning**: Navigate to your repository on GitHub, click the green **Code** button, select the **SSH** tab, and copy the URI (e.g., `git@github.com:jigonzalezan/ceg3120f24-jigonzalezan.git`).
4. **Clone via SSH**: Run `git clone git@github.com:jigonzalezan/ceg3120f24-jigonzalezan.git`.

### Setting up SSH Authentication and Connecting to an AWS Instance
1. **Retrieve Private Key**: Download the `.pem` private key file provided during AWS EC2 instance creation.
2. **Set Private Key Permissions**: Protect the key file by setting read-only permissions: `chmod 400 /path/to/your-key.pem`.
3. **Find Public IP**: Locate the Public IPv4 Address under **AWS Console > EC2 > Instances > Instance Details**.
4. **Establish SSH Connection**: Run `ssh -i "/path/to/your-key.pem" ubuntu@<PUBLIC_IP_ADDRESS>`.

### Using the Config File in the `.ssh` Folder
1. Create or edit `~/.ssh/config` and add an entry block:
   ```text
   Host aws-server
       HostName 54.210.10.1
       User ubuntu
       IdentityFile ~/.ssh/my-aws-key.pem
   ```

---

## 5. GitHub Actions

GitHub Actions is a tool used to automate tasks such as building, testing, and deploying applications.

### Workflow Files

* **Location**: Workflow files must be placed inside the `.github/workflows/` directory of the repository.
* **Format**: Workflows are written in YAML using the `.yml` or `.yaml` extension.
* **Example**: `.github/workflows/build.yml`.
* **Disable a workflow**: Go to the Actions tab on GitHub, select the workflow, open the three-dot menu, and select Disable workflow. This stops the workflow from being triggered without deleting its file.

### Workflow Structure

* **name**: Defines the name of the workflow.
* **on**: Specifies the event that triggers the workflow.
* **jobs**: Defines the jobs that the workflow will execute.
* **runs-on**: Specifies the runner where a job will execute.
* **steps**: Contains the individual tasks performed by a job.
* **run**: Executes a shell command.
* **uses**: Runs an existing action.

### Triggers

A trigger is an event that starts a workflow. For example, the following trigger runs a workflow whenever a commit is pushed to the main branch.

```yaml
on:
  push:
    branches:
      - main
```

Other triggers include `pull_request`, `schedule`, and `workflow_dispatch`.

* [GitHub Actions Events](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows)

### Jobs and Runners

A job contains a group of steps that execute on the same runner. A runner is the environment responsible for executing those steps. GitHub provides hosted runners, but users can also configure their own self-hosted runners.

The following example runs a job on an Ubuntu runner when changes are pushed to the main branch.

```yaml
name: Example Workflow

on:
  push:
    branches:
      - main

jobs:
  example-job:
    runs-on: ubuntu-latest
    steps:
      - name: Print message
        run: echo "Workflow started"

      - name: Check Docker version
        run: docker --version
```

* [GitHub Actions Runners](https://docs.github.com/en/actions/using-jobs/choosing-the-runner-for-a-job)

### GitHub Actions Marketplace

The GitHub Actions Marketplace contains existing actions that can be included in workflows instead of writing every task from scratch.

* [GitHub Actions Marketplace](https://github.com/marketplace?type=actions)

---

## 6. Dockerfiles

A Dockerfile is a text file containing the instructions needed to build a Docker image. Docker reads these instructions when the `docker build` command is executed.

### Dockerfile Instructions

* **FROM**: Specifies the base image used to build the new image.
  * *Example*: `FROM nginx:latest`

* **COPY**: Copies files or directories from the build context into the image.
  * *Example*: `COPY index.html /usr/share/nginx/html/index.html`

* **ADD**: Copies files into the image, similar to COPY, but can also extract local tar archives and download files from remote URLs.
  * *Example*: `ADD website.tar.gz /usr/share/nginx/html/`
  * **Difference between ADD and COPY**: COPY is preferred for simply copying local files. ADD provides additional functionality, such as automatically extracting local tar archives.

* **RUN**: Executes a command during the image build process.
  * *Example*: `RUN mkdir -p /usr/share/nginx/html/images`

* **CMD**: Specifies the default command executed when a container starts from the image. Unlike RUN, CMD is executed when the container starts, not when the image is built.
  * *Example*: `CMD ["nginx", "-g", "daemon off;"]`

* **EXPOSE**: Documents the port that the application uses inside the container. It does not automatically publish the port on the host.
  * *Example*: `EXPOSE 80`

### Dockerfile Example

The following Dockerfile creates an image for a simple website using Nginx.

```dockerfile
FROM nginx:latest

COPY index.html /usr/share/nginx/html/index.html

RUN mkdir -p /usr/share/nginx/html/images

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

To build the image from a directory containing the Dockerfile and index.html:

```bash
docker build -t my-website:latest .
```

To create and run a container from the image:

```bash
docker run -d -p 8080:80 --name my-website my-website:latest
```

The website can then be accessed at `http://localhost:8080`.

---

## 7. Docker Compose

Docker Compose is a tool used to define and manage applications that require one or more containers. Instead of running multiple `docker run` commands, we can define the containers and their configuration in a single YAML file.

### Compose File

The configuration is normally stored in a file called `compose.yaml` in the project's main directory. The older filename `docker-compose.yml` is also supported.

### File Structure

* **services**: Defines the containers that make up the application.
* **networks**: Defines the networks used for communication between containers.
* **volumes**: Defines persistent storage that can be used by containers.

### Service Configuration

* **image**: Specifies an existing Docker image.
  * *Example*: `image: nginx:latest`

* **build**: Builds an image from a Dockerfile instead of using an existing image.
  * *Example*: `build: ./website`

* **ports**: Maps host ports to container ports.
  * *Example*: `8080:80`

* **volumes**: Mounts storage or local directories inside a container.
  * *Example*: `db-data:/var/lib/mysql`

* **environment**: Defines environment variables inside the container.
  * *Example*: `MYSQL_DATABASE: website`

* **restart**: Specifies the restart policy of the container.
  * *Example*: `restart: unless-stopped`

* **depends_on**: Defines dependencies between services and controls their startup order. It does not guarantee that a service is ready to accept connections.
  * *Example*: `depends_on: [db]`

### Docker Compose Example

The following example runs a WordPress website and a MySQL database using two services.

```yaml
services:
  web:
    image: wordpress:latest
    ports:
      - "127.0.0.1:8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: website
      WORDPRESS_DB_PASSWORD: demo-password
      WORDPRESS_DB_NAME: website
    restart: unless-stopped
    depends_on:
      - db
    volumes:
      - web-data:/var/www/html
    networks:
      - website-network

  db:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: website
      MYSQL_USER: website
      MYSQL_PASSWORD: demo-password
      MYSQL_ROOT_PASSWORD: demo-root-password
    restart: unless-stopped
    volumes:
      - db-data:/var/lib/mysql
    networks:
      - website-network

networks:
  website-network:

volumes:
  web-data:
  db-data:
```

* **web**: Runs the WordPress website and maps local port 8080 to container port 80.
* **db**: Runs the MySQL database used by WordPress.
* **environment**: Provides the database configuration for both services.
* **depends_on**: Starts the database container before the web container.
* **website-network**: Allows the two containers to communicate using their service names.
* **web-data**: Stores the WordPress files.
* **db-data**: Stores the MySQL database files so the data is not lost when the container is removed.
* **restart**: Restarts the containers automatically unless they were manually stopped.

The passwords in this example are only for demonstration purposes. Real passwords should not be stored in a public repository.

### Docker Compose Commands

* **up**: Creates and starts the services. The `-d` flag runs them in the background.
  * *Example*: `docker compose -f compose.yaml up -d`

* **down**: Stops and removes the containers and networks created by Compose. Named volumes are preserved by default.
  * *Example*: `docker compose -f compose.yaml down`

* **ps**: Displays the status of the containers.
  * *Example*: `docker compose -f compose.yaml ps`

* **logs**: Displays the output generated by the containers.
  * *Example*: `docker compose -f compose.yaml logs web`

After starting the services and allowing them to initialize, the website can be accessed at `http://localhost:8080`.

---

## 8. Resources

### Course Notes

* [CEG3120 - Git and Bash 101](https://github.com/pattonsgirl/CEG3120/blob/main/CourseNotes/git-bash101.md): Git commands and repository structure.
* [CEG3120 - GitHub Actions 101](https://github.com/pattonsgirl/CEG3120/blob/main/CourseNotes/github-actions.md): Workflows, triggers, jobs, runners, and actions.
* [CEG3120 - Containers](https://github.com/pattonsgirl/CEG3120/blob/main/CourseNotes/containers.md): Docker commands, container management, and Dockerfile instructions.

### Additional Resources

* [GitHub Actions Documentation](https://docs.github.com/en/actions): Workflow configuration and management.
* [Docker Personal Access Tokens](https://docs.docker.com/security/access-tokens/personal-access-tokens/): Creating and using personal access tokens.
* [Docker Compose Documentation](https://docs.docker.com/compose/): Compose file structure, service configuration, and commands.

### AI Assistance

ChatGPT was used to help organize the new sections, explain commands in English, provide some example configurations, and check the Bonus 3 requirements against the course notes.

The main requests were in Spanish but they were related to:

* Organizing the README and its sections.
* Explaining technical concepts and commands in English.
* Finding relevant information in the course notes.
* Providing examples of Docker commands and configuration files.
* Checking that the documentation meets the Bonus 3 rubric requirements.