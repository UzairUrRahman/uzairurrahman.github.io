# Dockerfile Generator and Docker Compose Builder

## Practical User Guide, Step-by-Step Instructions, Examples, and Reference Templates

**Purpose:** This guide explains how to create a Dockerfile with the
EaseCloud Dockerfile Generator and how to create a `docker-compose.yml`
file with the DevTools Docker Compose Builder. It includes the concepts
behind each file, field-by-field instructions, working examples, sample
images, validation steps, common mistakes, and practical workflows.

**Tools covered**

1.  EaseCloud Dockerfile Generator:
	https://www.easecloud.io/tools/code-generators/dockerfile-generator/
2.  DevTools Docker Compose Builder:
	https://www.devtools.tools/docker-compose-builder

> Important: These websites generate configuration text. They do not
> automatically understand every detail of your application, guarantee
> that the generated configuration will run, or replace testing. Treat
> generated output as a starting point and review it against your
> application's actual runtime requirements.

---- 

# 1. Understand the Two Files First

Dockerfile and Docker Compose are related, but they solve different
problems.

## 1.1 What is a Dockerfile?

A Dockerfile is a text file containing instructions Docker uses to build
a Docker image.

Think of it as a recipe for packaging one application into an image. It
tells Docker:

-   Which starting image or operating-system/runtime environment to use.
-   Where the application files should live inside the image.
-   Which system or application dependencies to install.
-   Which project files to copy.
-   Which build command to execute, if required.
-   Which port the application listens on.
-   Which command starts the application when a container is launched.
-   Which user should run the application.

A Dockerfile is normally named exactly:

Dockerfile

It has no file extension.

### Dockerfile, image, and container

These three terms are not interchangeable:

---- 
  Term                    Meaning                 Example
---- 
  Dockerfile              Instructions used to    `Dockerfile`
                      build an image          

  Image                   Packaged application    `my-api:1.0`
                      template created from a 
                      Dockerfile, or          
                      downloaded from a       
                      registry                

  Container               A running or stopped    `my-api-container`
                      instance created from   
                      an image                
---- 

The usual flow is:

Application source code
        |
        v
    Dockerfile
        |
        | docker build
        v
    Docker image
        |
        | docker run
        v
    Running container

## 1.2 What is Docker Compose?

Docker Compose is a tool for defining and running an application made up
of one or more containers.

It is especially useful when an application requires several components,
for example:

-   A web application.
-   A backend API.
-   A PostgreSQL or MySQL database.
-   A Redis cache.
-   A reverse proxy such as Nginx.
-   A background worker.
-   A monitoring service.

Instead of starting each container manually with long `docker run`
commands, you define the services in one YAML file and manage the stack
together.

The conventional filename is:

compose.yaml

The commonly used filename `docker-compose.yml` is also supported.

### Example architecture

                 User / Browser
                       |
                       v
                 Nginx (80/443)
                       |
                       v
                Web / API service
                  /          \
                 v            v
            PostgreSQL      Redis
              database      cache

Compose describes the services and how they connect. It can also define
ports, persistent storage, environment variables, networks, restart
policies, health checks, and dependencies.

## 1.3 When do you need each file?

---- 
  Situation                          Dockerfile              Compose file
---- 
  Build an image for                        Yes                  Optional
  your own  application
  Run one prebuilt                 Not required                  Optional
  image, such as  Nginx
  Run an application            Usually for the                       Yes
  and PostgreSQL                    application 
  together
  Run WordPress and       Not required if using                       Yes
  MySQL                         official images 

  Run a custom                          Usually                       Yes
  Node.js API and  Redis
  Run a prebuilt                   Not required              Not required
  Docker image with  one `docker run`  command
  Manage multiple     Depends on whether images                       Yes
  related containers                 are custom 
  as one stack  -----------------------------------------------------------------------

**Key distinction:** A Dockerfile builds an image. Compose configures
and runs containers from images. A Compose service can use an image
downloaded from a registry or build an image from a local Dockerfile.

---- 

# 2. Before You Use the Generators

Prepare the following information before generating either file.

## 2.1 Application information

For a custom application, identify:

1.  **Language:** Node.js, Python, Go, Java, PHP, Ruby, or another
	runtime.
2.  **Framework:** Express, NestJS, FastAPI, Django, Spring Boot,
	Laravel, Rails, etc.
3.  **Application entry point:** For example, `server.js`, `main.py`,
	`app.py`, or a compiled executable.
4.  **Build command:** For example, `npm run build`, `go build`, or
	`mvn package`.
5.  **Start command:** For example, `npm start`, `python app.py`, or
	`java -jar app.jar`.
6.  **Internal listening port:** The port the application actually
	listens on inside the container.
7.  **Dependencies:** Packages, system libraries, database clients, or
	other runtime requirements.
8.  **Persistent data:** Files that must survive container replacement,
	such as uploads or database files.
9.  **Configuration:** Environment variables, configuration files, and
	secrets.
10. **Health endpoint:** If available, an endpoint such as `/health`
	that can report whether the service is ready.

Do not assume that the port shown in a tutorial is correct for your
application. Confirm the actual port from the application configuration.

## 2.2 Decide whether you need a custom image

There are two common approaches.

**Approach A: Use an existing image**

Use this when a maintained image already exists for the service.
Examples:

-   `nginx:1.27`
-   `postgres:16`
-   `redis:7-alpine`
-   `python:3.12-slim`
-   `node:22-alpine`

You generally do not need to write a Dockerfile for these services.
Compose can reference the image directly.

**Approach B: Build your own image**

Use this when you have application source code or need a custom runtime
configuration. You create a Dockerfile and then either:

-   Build it with `docker build`, or
-   Tell Compose to build it using a `build:` section.

## 2.3 Choose image tags carefully

An image name often looks like:

repository:tag

Examples:

-   `node:22-alpine`
-   `python:3.12-slim`
-   `postgres:16`
-   `nginx:1.27`

The tag identifies a particular version or variant. Avoid relying on
`latest` for important production deployments because the image may
change when you pull it again. Prefer an intentional version tag, and
use an approved digest-pinning policy when reproducibility is especially
important.

Alpine images are often smaller, but not every application or native
dependency works with Alpine without extra configuration. A slim
Debian-based image can be a more compatible choice.

---- 

# 3. EaseCloud Dockerfile Generator

**Tool:**
https://www.easecloud.io/tools/code-generators/dockerfile-generator/

The EaseCloud page describes a generator for Node.js, Python, Go, Java,
PHP, and Ruby. Its visible generator fields include:

-   Language
-   Base Image
-   Working Directory
-   Port
-   Build Command
-   Start Command

The page describes support for optimization patterns such as multi-stage
builds, layer optimization, minimal images, and security practices. The
exact options and generated output may change as the website is updated.

## 3.1 What the generator is for

Use this generator when you want a starting Dockerfile without writing
every Docker instruction manually.

Typical examples:

-   Containerizing a Node.js API.
-   Packaging a Python FastAPI application.
-   Building a Go service.
-   Packaging a Java application.
-   Running a PHP application.
-   Containerizing a Ruby application.

The generator asks for the application runtime and key commands, then
produces Dockerfile text that you can copy and save in your project.

## 3.2 Step-by-step: open and prepare the generator

1.  Open the EaseCloud Dockerfile Generator link.
2.  Find the section titled **Dockerfile Generator**.
3.  Identify the language used by your application.
4.  Check the project's actual runtime version.
5.  Decide the base image that matches the project.
6.  Confirm the application's working directory and internal port.
7.  Identify the build command and start command from the project.
8.  Enter the values in the form.
9.  Select **Generate Dockerfile**.
10. Review the generated text before using it.
11. Copy the output.
12. Create a file named `Dockerfile` in the root of your application
	project.
13. Paste the generated instructions into that file.
14. Save the file and test the build locally.

## 3.3 Field-by-field explanation

### A. Language

Select the programming language used by the application.

---- 
  Language                Example application     Typical base image
---- 
  Node.js                 Express, NestJS,        `node:22-alpine` or
                      Next.js backend         `node:22-slim`

  Python                  FastAPI, Flask, Django  `python:3.12-slim`

  Go                      REST API, compiled      `golang:1.23-alpine` for
                      service                 build stage

  Java                    Spring Boot application `eclipse-temurin:21-jre`
                                              for runtime

  PHP                     Laravel, Symfony        A suitable PHP CLI or FPM
                                              image

  Ruby                    Rails, Sinatra          `ruby:3.3-slim`
---- 

Use a runtime version supported by the application. The examples are
illustrative; check the version required by the repository and the
currently maintained image tags.

### B. Base Image

The base image is the starting environment for your Dockerfile.

For example:

FROM node:22-alpine

This tells Docker to start from the Node.js 22 Alpine image.

Other examples:

FROM python:3.12-slim

FROM golang:1.23-alpine

FROM eclipse-temurin:21-jre

**How to select it:**

-   Match the language and version required by the application.
-   Prefer maintained official images or trusted publisher images.
-   Consider compatibility with native libraries.
-   Prefer smaller images when they are compatible with your
	application.
-   Do not select an image solely because its size is small.

### C. Working Directory

The working directory is the location inside the image where application
commands will run.

Example:

WORKDIR /app

After this instruction, relative paths such as `COPY . .` and commands
such as `npm install` are evaluated relative to `/app`.

Common choices include:

/app
/usr/src/app
/var/www/html

For a typical Node.js or Python service, `/app` is a simple and
understandable choice.

### D. Port

Enter the port on which the application listens \*\*inside the
container\*\*.

Examples:

-   Node.js API: `3000`
-   FastAPI: `8000`
-   Flask: `5000`
-   Spring Boot: `8080`
-   Nginx HTTP: `80`

A Dockerfile may contain:

EXPOSE 3000

`EXPOSE` documents the intended container port. It does not publish that
port to the host machine. Publishing is configured with `ports:` in
Compose or `-p` with `docker run`.

Also ensure the application listens on an address reachable from outside
its own process, commonly `0.0.0.0`, rather than only `127.0.0.1`.

### E. Build Command

A build command prepares the application for execution, if the project
needs a build step.

Examples:

---- 
  Project                             Possible build command
---- 
  Node.js / TypeScript                `npm run build`

  Go                                  `go build -o app .`

  Java / Maven                        `mvn package`

  Java / Gradle                       `./gradlew bootJar`

  Frontend application                `npm run build`

  Python                              Often no separate compile step;
                                  install dependencies instead
---- 

Do not enter a command just because the field exists. Some applications
do not require a separate build command. A generator may interpret an
empty field differently from a field containing a command, so review the
output.

### F. Start Command

The start command launches the application when the container starts.

Examples:

npm start

node server.js

python app.py

uvicorn main:app --host 0.0.0.0 --port 8000

java -jar app.jar

Use the command actually supported by your project. For example, a
FastAPI project may use `uvicorn`, while a Django project may use a
different production server configuration.

## 3.4 Example 1: Node.js Express API

**Scenario**

A Node.js Express application has:

-   `package.json`
-   `package-lock.json`
-   `server.js`
-   An application listening on port `3000`
-   A start script named `start`

**Suggested generator inputs**

  Generator field     Value
---- 
  Language            Node.js
  Base Image          `node:22-alpine`
  Working Directory   `/app`
  Port                `3000`
  Build Command       Leave empty if no build is needed
  Start Command       `npm start`

**Illustrative Dockerfile output**

FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --omit=dev

COPY . .

ENV NODE_ENV=production

EXPOSE 3000

CMD ["npm", "start"]

**Explanation**

-   `FROM` selects the Node.js runtime.
-   `WORKDIR` sets the application directory.
-   `COPY package*.json ./` copies package manifests first.
-   `RUN npm ci --omit=dev` installs production dependencies from the
	lock file.
-   `COPY . .` copies the remaining application source.
-   `ENV` sets the runtime environment.
-   `EXPOSE` documents the application port.
-   `CMD` defines the default startup command.

This example assumes a valid lock file and a `start` script in
`package.json`. If the project compiles TypeScript or another source
format, use a build stage and copy the compiled output into a runtime
stage.

## 3.5 Example 2: Python FastAPI application

**Scenario**

A FastAPI application has:

-   `main.py`
-   `requirements.txt`
-   An application object named `app`
-   An internal port of `8000`

**Suggested generator inputs**

  Generator field     Value
---- 
  Language            Python
  Base Image          `python:3.12-slim`
  Working Directory   `/app`
  Port                `8000`
  Build Command       Usually leave empty for a simple app
  Start Command       `uvicorn main:app --host 0.0.0.0 --port 8000`

**Illustrative Dockerfile output**

FROM python:3.12-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]

**Explanation**

-   `PYTHONDONTWRITEBYTECODE` avoids writing `.pyc` files.
-   `PYTHONUNBUFFERED` makes application logs appear promptly.
-   Dependencies are installed before the rest of the source is copied,
	improving build-cache reuse.
-   Uvicorn binds to `0.0.0.0` so the container port can be reached
	through Docker networking.

If the application needs OS packages or compiled Python dependencies,
install the required system libraries explicitly.

## 3.6 Example 3: Go application

Go applications are commonly compiled into a binary. A multi-stage build
can use a Go image to compile the program and a smaller runtime image to
execute it.

**Illustrative Dockerfile**

FROM golang:1.23-alpine AS builder

WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /out/app .

FROM alpine:3.21

WORKDIR /app
COPY --from=builder /out/app ./app

EXPOSE 8080
CMD ["./app"]

The exact Go version and runtime dependencies must match the project. If
the binary uses CGO or requires certificates, timezone data, or shared
libraries, the runtime stage must include those requirements.

## 3.7 Example 4: Java Spring Boot application

A Java project may need a build tool such as Maven or Gradle. A
multi-stage build separates compilation from execution.

**Illustrative Maven example**

FROM maven:3.9-eclipse-temurin-21 AS builder

WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn -B package -DskipTests

FROM eclipse-temurin:21-jre

WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar

EXPOSE 8080
CMD ["java", "-jar", "app.jar"]

This example assumes the project produces one runnable JAR in `target/`.
Review the artifact name and build process for the actual repository.
Skipping tests in a sample build is not a recommendation to skip tests
in CI/CD.

## 3.8 Example 5: PHP application

PHP deployment depends on the application and web-server architecture. A
Laravel application, for example, may use PHP-FPM behind Nginx.

A simplified PHP-FPM image might begin with:

FROM php:8.3-fpm

WORKDIR /var/www/html

COPY . .

EXPOSE 9000

CMD ["php-fpm"]

This is only a starting point. Real Laravel or Symfony projects may need
PHP extensions, Composer dependencies, correct file permissions, cache
preparation, and a separate Nginx service. PHP-FPM port `9000` is not an
ordinary browser-facing HTTP port.

## 3.9 Example 6: Ruby application

A simplified Ruby application might use:

FROM ruby:3.3-slim

WORKDIR /app

COPY Gemfile Gemfile.lock ./
RUN bundle install

COPY . .

EXPOSE 3000

CMD ["bundle", "exec", "ruby", "app.rb"]

For Rails, use the application's actual production startup command and
asset preparation process. A Rails application may also need a database
service and persistent storage.

## 3.10 What is a multi-stage Dockerfile?

A multi-stage Dockerfile uses more than one `FROM` instruction. One
stage can compile or build the application; another stage contains only
the files required to run it.

Benefits:

-   Build tools do not need to be included in the final runtime image.
-   The final image can be smaller.
-   Build and runtime responsibilities are separated.
-   Fewer unnecessary packages may reduce the attack surface.

General pattern:

FROM build-image AS builder
WORKDIR /src
COPY . .
RUN build-command

FROM runtime-image
WORKDIR /app
COPY --from=builder /src/output ./output
CMD ["./output"]

The actual paths and commands depend on the language and project.

## 3.11 Add a `.dockerignore` file

A Dockerfile is not the only file that affects the build. A
`.dockerignore` file tells Docker which files should not be sent as
build context.

Example:

.git
.gitignore
node_modules
.env
.env.*
*.log
coverage
dist
.DS_Store

Adjust this list for your project. Do not exclude files that the
Dockerfile needs to build the application. Keep secrets out of the build
context wherever possible.

## 3.12 Save and test the generated Dockerfile

From the project directory:

docker build -t my-app:1.0 .

If the build succeeds, start a test container. For an application
listening on port 3000:

docker run --rm -p 3000:3000 my-app:1.0

Open the application using the host machine and the published port, for
example `http://localhost:3000`.

Useful commands:

docker images
docker ps
docker ps -a
docker logs <container-name-or-id>
docker inspect <container-name-or-id>

If the container exits immediately, inspect its logs and confirm the
startup command, required environment variables, and application entry
point.

---- 

# 4. DevTools Docker Compose Builder

**Tool:** https://www.devtools.tools/docker-compose-builder

The DevTools builder lets you describe services through a form and
generates a `docker-compose.yml` configuration in the browser.

The page currently exposes these key concepts:

-   Multiple services.
-   Service name.
-   Image.
-   Host-to-container port mappings.
-   Volumes.
-   Environment variables.
-   Command override.
-   Service dependencies.
-   Restart policy.
-   Adding another service.
-   Generating and copying the YAML output.

The page also demonstrates examples with Nginx and PostgreSQL, a single
API service, and a three-service API/database/cache stack. It describes
named-volume detection, quoting port mappings, and using the current
Compose Specification without the obsolete top-level `version:` field.

## 4.1 What is a service?

A service is a definition for a container or group of equivalent
containers within a Compose application.

Examples:

  Service name   Typical image                Purpose
---- 
  `web`          `nginx:1.27`                 Web server or reverse proxy
  `api`          A custom application image   Backend API
  `db`           `postgres:16`                Relational database
  `cache`        `redis:7-alpine`             Cache or queue
  `worker`       Same custom image as API     Background jobs
  `adminer`      `adminer`                    Database administration interface

A service name is also commonly used as a DNS hostname by other services
on the same Compose network. For example, an API can connect to
PostgreSQL using hostname `db` when the database service is named `db`.

## 4.2 Step-by-step: open the Compose Builder

1.  Open https://www.devtools.tools/docker-compose-builder.
2.  Find the section titled **Docker Compose Builder**.
3.  Review the example presets, if available.
4.  Choose a sample closest to your intended architecture, or configure
	the services manually.
5.  Set the number of services or use **Add service** to add another
	service.
6.  Configure each service separately.
7.  Enter image names and tags.
8.  Add port mappings only when host access is required.
9.  Add volumes for persistent data or bind-mounted files.
10. Add environment variables required by each service.
11. Set a command override only when the image's default command is not
	suitable.
12. Configure service dependencies where appropriate.
13. Select a restart policy.
14. Generate or review the YAML output.
15. Copy the output into a file named `compose.yaml` or
	`docker-compose.yml`.
16. Validate the file and test the stack.

## 4.3 Field-by-field explanation

### A. Service name

This is the logical name of the service in the Compose file.

Examples:

web
api
db
cache
worker

Use short, descriptive names. Avoid spaces. Other containers can
normally reach the service using this name on the shared Compose
network.

### B. Image

The image identifies the container image to run.

Examples:

nginx:1.27
postgres:16
redis:7-alpine
adminer:latest

For your own application, you can use an image you have already built:

my-api:1.0

If you want Compose to build the image from a local Dockerfile, use a
`build:` configuration. A simple builder form that only asks for an
image may not expose every advanced Compose feature. In that case, edit
the generated YAML manually.

### C. Ports

Ports use this format:

HOST_PORT:CONTAINER_PORT

Examples:

3000:3000
8080:80
5433:5432

The left side is the port on the Docker host. The right side is the port
inside the container.

Example:

ports:
  - "8080:80"

This maps host port `8080` to container port `80`.

Important points:

-   Quote port mappings in YAML.
-   The container application must actually listen on the container
	port.
-   Do not publish a database port to the internet unless there is a
	clear requirement and appropriate protection.
-   If only other Compose services need to access a database, you may
	not need a host `ports:` mapping at all.
-   If a host port is already in use, select another host port.

### D. Volumes

Volumes allow data or files to be available inside containers.

Two common types are named volumes and bind mounts.

**Named volume**

volumes:
  - pgdata:/var/lib/postgresql/data

This stores PostgreSQL data in a Docker-managed volume named `pgdata`.

**Bind mount**

volumes:
  - ./uploads:/app/uploads

This maps a directory from the host project directory into the
container.

More examples:

volumes:
  - ./config:/etc/myapp:ro
  - ./data:/var/lib/myapp

The `:ro` suffix makes a mount read-only inside the container.

At the top level, named volumes must be declared:

volumes:
  pgdata:

Bind mounts that refer to host paths such as `./data` or `/srv/app/data`
do not need a top-level named-volume declaration.

**Which should you choose?**

---- 
  Requirement                         Recommended option
---- 
  Database files that must persist    Named volume

  Edit application files from the     Bind mount
  host
  Provide a read-only configuration   Read-only bind mount
  directory
  Keep uploads in a known host        Bind mount or a named volume,
  directory                           depending on backup needs
---- 

Do not store important database data only in the container's writable
layer. Replacing a container can remove that data.

### E. Environment variables

Environment variables configure the application without hardcoding
settings into the image.

Example:

environment:
  - NODE_ENV=production
  - PORT=3000
  - DATABASE_URL=postgresql://appuser:password@db:5432/app

The builder accepts entries in `KEY=value` form, one per line.

For secrets, avoid putting real passwords directly in a Compose file
that may be committed to source control. Use a `.env` file for local
configuration or a proper secrets-management solution for production.

Example `.env` file:

POSTGRES_DB=app
POSTGRES_USER=appuser
POSTGRES_PASSWORD=replace-with-a-strong-secret

Then reference the variables in Compose:

environment:
  POSTGRES_DB: ${POSTGRES_DB}
  POSTGRES_USER: ${POSTGRES_USER}
  POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}

Keep `.env` out of Git by adding it to `.gitignore`. A `.env` file is
convenient, but it is not by itself a complete production
secrets-management system.

### F. Command override

A command override replaces or supplies the command used to start the
container.

Example:

command: node server.js

Other examples:

command: python worker.py

command: ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]

Only set this if the image's default command is not the command you
want. Incorrect overrides can prevent an otherwise valid image from
starting.

### G. Depends on

This defines a service dependency.

Example:

depends_on:
  - db
  - cache

This expresses startup ordering. It does **not**, by itself, guarantee
that the database is ready to accept connections.

For readiness-aware startup, define a health check for the database and
use a supported long-form dependency condition such as
`service_healthy`, where appropriate.

### H. Restart policy

The builder offers common restart policies:

---- 
  Policy                              Meaning
---- 
  `no`                                Do not automatically restart

  `always`                            Always restart the container when
                                  Docker applies the restart policy

  `on-failure`                        Restart after a non-zero exit,
                                  subject to any retry limit

  `unless-stopped`                    Restart unless the container was
                                  explicitly stopped
---- 

For many long-running self-hosted services, `unless-stopped` is a
practical default. Choose based on the service's operational
requirements.

---- 

# 5. Docker Compose Examples

The following examples are templates. Adjust image versions, ports,
credentials, health checks, paths, and commands for the actual
application.

## 5.1 Example A: Nginx only

**Use case:** Run a simple Nginx web server without building a custom
image.

services:
  web:
    image: nginx:1.27
    ports:
      - "8080:80"
    restart: unless-stopped

Save as `compose.yaml`, then run:

docker compose up -d

Open:

http://localhost:8080

Stop it:

docker compose down

This example does not require a Dockerfile because it uses a prebuilt
Nginx image.

## 5.2 Example B: PostgreSQL database only

**Use case:** Run PostgreSQL and preserve its database files in a named
volume.

services:
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    restart: unless-stopped

volumes:
  pgdata:

Create a `.env` file in the same directory:

POSTGRES_PASSWORD=replace-with-a-strong-password

Start it:

docker compose up -d

Check logs:

docker compose logs -f db

The database is available to other services on the Compose network using
hostname `db` and port `5432`. No host port is published in this
example.

## 5.3 Example C: Node.js API + PostgreSQL

**Use case:** A custom Node.js API connects to a PostgreSQL database.

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
      PORT: 3000
      DATABASE_URL: postgresql://appuser:${POSTGRES_PASSWORD}@db:5432/app
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:16
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d app"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

volumes:
  pgdata:

Example `.env`:

POSTGRES_PASSWORD=replace-with-a-strong-password

This Compose file uses a local Dockerfile to build the API image. The
`db` health check helps Compose wait for PostgreSQL readiness before
starting the dependent API service. The API should still implement
connection retries because dependencies can become unavailable after
startup.

Start the application:

docker compose up -d --build

View all services:

docker compose ps

View API logs:

docker compose logs -f api

## 5.4 Example D: FastAPI + MongoDB

**Use case:** A Python FastAPI service uses MongoDB.

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    environment:
      MONGO_URL: mongodb://mongo:27017/app
    depends_on:
      mongo:
        condition: service_healthy
    restart: unless-stopped

  mongo:
    image: mongo:7
    volumes:
      - mongodata:/data/db
    healthcheck:
      test: ["CMD", "mongosh", "--quiet", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

volumes:
  mongodata:

The API connects to `mongo`, which is the Compose service name. It does
not use `localhost` to reach another container.

## 5.5 Example E: Nginx + PHP-FPM

**Use case:** Nginx serves web requests and forwards PHP requests to
PHP-FPM.

services:
  web:
    image: nginx:1.27
    ports:
      - "8080:80"
    volumes:
      - ./src:/var/www/html:ro
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - php
    restart: unless-stopped

  php:
    image: php:8.3-fpm
    volumes:
      - ./src:/var/www/html
    restart: unless-stopped

A matching Nginx configuration is required. The exact PHP-FPM upstream
should use the Compose service name and port, typically `php:9000`. This
example is not a complete Laravel deployment; framework-specific
dependencies, extensions, permissions, and production configuration may
be required.

## 5.6 Example F: WordPress + MySQL

**Use case:** Run a WordPress site with a MySQL database.

services:
  wordpress:
    image: wordpress:php8.3-apache
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: ${MYSQL_PASSWORD}
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress_data:/var/www/html
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 10
    restart: unless-stopped

volumes:
  wordpress_data:
  mysql_data:

Example `.env`:

MYSQL_PASSWORD=replace-with-a-strong-password
MYSQL_ROOT_PASSWORD=replace-with-a-different-strong-password

For a public production deployment, add TLS, backups, update procedures,
security hardening, and a deliberate network exposure strategy.

## 5.7 Example G: API + PostgreSQL + Redis

**Use case:** A backend API needs both a relational database and a
cache.

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
      DATABASE_URL: postgresql://appuser:${POSTGRES_PASSWORD}@db:5432/app
      REDIS_URL: redis://cache:6379
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d app"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  cache:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redisdata:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

volumes:
  pgdata:
  redisdata:

Example `.env`:

POSTGRES_PASSWORD=replace-with-a-strong-password

The API uses `db` and `cache` as hostnames. These names resolve through
the Compose network. The database and Redis ports are not exposed to the
host in this example because only the API needs to reach them.

## 5.8 Example H: Nginx + application + database

A common three-tier architecture:

services:
  nginx:
    image: nginx:1.27
    ports:
      - "8080:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - api
    restart: unless-stopped

  api:
    build:
      context: .
      dockerfile: Dockerfile
    expose:
      - "3000"
    environment:
      DATABASE_URL: postgresql://appuser:${POSTGRES_PASSWORD}@db:5432/app
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:16
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d app"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

volumes:
  pgdata:

`expose` documents an internal port for inter-service communication; it
does not publish that port on the host. Nginx must have a configuration
that forwards requests to the `api` service.

---- 

# 6. How to Use the DevTools Builder for These Examples

The builder's visible form is designed around service-level inputs. For
a basic multi-container stack, configure one service at a time.

## 6.1 Example: Nginx + PostgreSQL using the form

**Service 1**

  Field              Value
---- 
  Service name       `web`
  Image              `nginx:1.27`
  Ports              `8080:80`
  Volumes            Leave empty for this simple test
  Environment        Leave empty
  Command override   Leave empty
  Depends on         `db` if the web service genuinely requires it
  Restart policy     `unless-stopped`

**Service 2**

  Field              Value
---- 
  Service name       `db`
  Image              `postgres:16`
  Ports              Leave empty unless host access is needed
  Volumes            `pgdata:/var/lib/postgresql/data`
  Environment        `POSTGRES_DB=app` and credentials
  Command override   Leave empty
  Depends on         Leave empty
  Restart policy     `unless-stopped`

Then:

1.  Review the generated YAML.
2.  Confirm the `pgdata` named volume is declared at the top level.
3.  Confirm the port is quoted as `"8080:80"`.
4.  Confirm credentials are not hardcoded in a file that will be
	committed.
5.  Save and validate the file.

The builder's example output may include additional defaults such as
health checks and a network. Do not assume every generated default is
appropriate for every image; review it.

## 6.2 Example: one custom API service

---- 
  Field                               Example value
---- 
  Service name                        `api`

  Image                               `node:22-alpine` for a simple
                                  prebuilt runtime, or your own image

  Ports                               `3000:3000`

  Volumes                             `./data:/app/data`

  Environment                         `NODE_ENV=production`

  Command override                    `node server.js` if needed

  Depends on                          Add actual dependency service names

  Restart policy                      `unless-stopped`
---- 

If you are using your own application source code, a `build:` block may
be more suitable than simply using `node:22-alpine` as the image. The
runtime image alone does not automatically contain your application
source or dependencies.

## 6.3 Example: API + database + cache

Create three services:

**API**

-   Name: `api`
-   Image: custom application image, or configure `build:` manually
-   Port: `3000:3000`
-   Environment: `DATABASE_URL=...` and `REDIS_URL=...`
-   Dependencies: `db, cache`
-   Restart: `unless-stopped`

**Database**

-   Name: `db`
-   Image: `postgres:16-alpine`
-   Volume: `pgdata:/var/lib/postgresql/data`
-   Environment: database name, user, and password
-   Restart: `unless-stopped`

**Cache**

-   Name: `cache`
-   Image: `redis:7-alpine`
-   Volume: `redisdata:/data` if persistence is required
-   Restart: `unless-stopped`

After generation, manually add or verify health checks, secure
environment-variable handling, and any advanced `build:` or dependency
conditions that the form does not expose.

---- 

# 7. Understanding Important Compose YAML Sections

A Compose file is YAML. Indentation matters.

## 7.1 `services`

services:
  api:
    image: my-api:1.0
  db:
    image: postgres:16

The top-level `services` key contains each service definition.

## 7.2 `build`

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile

This tells Compose to build an image from the current project directory
using the specified Dockerfile.

## 7.3 `image`

image: postgres:16

This tells Compose which image to use. If the image is not available
locally, Docker may pull it from a registry.

## 7.4 `ports`

ports:
  - "8080:80"

This publishes container port 80 on host port 8080.

## 7.5 `expose`

expose:
  - "3000"

This documents an internal service port without publishing it to the
host.

## 7.6 `volumes`

volumes:
  - pgdata:/var/lib/postgresql/data

This attaches persistent storage to the container.

## 7.7 `environment`

environment:
  NODE_ENV: production
  PORT: "3000"

This provides environment variables to the container. Quote values where
YAML type interpretation could be surprising.

## 7.8 `depends_on`

depends_on:
  db:
    condition: service_healthy

This can wait for the dependency's health check to pass before starting
the dependent service. The dependency must define a meaningful health
check.

## 7.9 `healthcheck`

healthcheck:
  test: ["CMD", "redis-cli", "ping"]
  interval: 10s
  timeout: 5s
  retries: 5

A health check allows Docker to report whether the service is healthy
according to the specified test. The command must exist in the image and
accurately test the service.

## 7.10 `networks`

services:
  api:
    networks:
      - appnet
  db:
    networks:
      - appnet

networks:
  appnet:

Services attached to the same user-defined Compose network can normally
reach one another using their service names.

## 7.11 `restart`

restart: unless-stopped

This configures the container restart policy.

## 7.12 `version`

Modern Docker Compose uses the Compose Specification. A top-level
`version:` key is obsolete and generally should not be added to new
Compose files.

---- 

# 8. How Dockerfile and Compose Work Together

A common real-world workflow is:

1.  The developer writes application source code.
2.  The Dockerfile describes how to package that source code.
3.  Compose describes the application services and how they run
	together.
4.  Compose builds the custom application image.
5.  Compose pulls any required third-party images.
6.  Compose creates the network and volumes.
7.  Compose starts the containers.
8.  The services communicate over the Compose network.

Example project structure:

my-project/
├── Dockerfile
├── compose.yaml
├── .dockerignore
├── .env
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
└── src/

Example `compose.yaml`:

services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
      DATABASE_URL: postgresql://appuser:${POSTGRES_PASSWORD}@db:5432/app
    depends_on:
      db:
        condition: service_healthy
    restart: unless-stopped

  db:
    image: postgres:16
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: appuser
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U appuser -d app"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

volumes:
  pgdata:

Example `.env`:

POSTGRES_PASSWORD=replace-with-a-strong-password

Start the stack:

docker compose up -d --build

This single command builds the API image, pulls the PostgreSQL image if
needed, creates the required resources, and starts the services.

---- 

# 9. Docker Image Examples and Their Typical Uses

The following are examples of commonly used images. They are not all
interchangeable, and a service may need additional configuration.

---- 
  Image                       Typical use             Usually needs a custom
                                                  Dockerfile?
---- 
  `nginx:1.27`                Web server, reverse     No, unless customizing
                          proxy, static content   the image

  `postgres:16`               PostgreSQL database     No

  `mysql:8.4`                 MySQL database          No

  `redis:7-alpine`            Cache, queue, in-memory No
                          data store              

  `mongo:7`                   MongoDB database        No

  `adminer`                   Browser-based database  No
                          administration          

  `wordpress:php8.3-apache`   WordPress application   No for a basic
                                                  deployment

  `node:22-alpine`            Node.js runtime/base    Usually yes for your
                          for a custom app        application

  `python:3.12-slim`          Python runtime/base for Usually yes for your
                          a custom app            application

  `golang:1.23-alpine`        Go build environment    Usually yes for a
                                                  custom app

  `eclipse-temurin:21-jre`    Java runtime            Usually yes for your
                                                  application

  `php:8.3-fpm`               PHP FastCGI runtime     Often used with Nginx

  `ruby:3.3-slim`             Ruby runtime            Usually yes for your
                                                  application
---- 

Before using any image, review its official documentation, supported
tags, required environment variables, exposed ports, storage paths, and
update policy.

---- 

# 10. Validation and Testing

Never assume a generated file is valid just because the generator
produced output.

## 10.1 Validate a Dockerfile

Build it:

docker build -t test-app:local .

If it fails:

-   Read the first meaningful error in the build output.
-   Confirm the base image tag exists.
-   Check whether copied files exist in the build context.
-   Confirm dependency manifests are present.
-   Verify the build command.
-   Review `.dockerignore`.
-   Check whether required OS libraries are installed.

## 10.2 Validate a Compose file

Run:

docker compose config

This parses and renders the Compose configuration. It is a useful first
check for YAML and Compose syntax issues.

Check the services:

docker compose config --services

Start the stack:

docker compose up -d --build

Check status:

docker compose ps

Follow logs:

docker compose logs -f

Follow logs for one service:

docker compose logs -f api

Stop the stack:

docker compose down

Stop the stack and remove named volumes:

docker compose down -v

**Warning:** `docker compose down -v` removes the Compose-managed named
volumes for the project. This can permanently delete database data. Do
not run it on a stack containing data you need to keep unless you have a
verified backup and intend to remove that data.

## 10.3 Check container health and details

docker ps
docker inspect <container-name-or-id>
docker logs <container-name-or-id>
docker volume ls
docker network ls

For a container that is running but unreachable, check:

-   Is the application listening on the expected internal port?
-   Is it bound to `0.0.0.0` where necessary?
-   Is the host port mapped correctly?
-   Is the host firewall allowing access?
-   Are the application and database on the same Compose network?
-   Is the application connecting to the service name rather than
	`localhost`?
-   Are environment variables correct?

---- 

# 11. Common Mistakes and How to Avoid Them

---- 
  Mistake                 Why it causes problems  Better approach
---- 
  Using the wrong         Docker forwards traffic Confirm the
  internal port           to a port where nothing application's listening
                      is listening            port

  Using `localhost` for   `localhost` means the   Use the Compose service
  another container       current container       name, such as `db`

  Forgetting persistent   Data may be lost when a Use a named volume or a
  database storage        container is replaced   deliberate bind mount

  Putting passwords       Secrets may be          Use environment
  directly in YAML        committed or shared     substitution or a
                                              secrets solution

  Assuming `depends_on`   A database process may  Use health checks and
  means ready             start before it accepts application retry logic
                      connections             

  Overriding the wrong    The container exits or  Confirm the image's
  command                 starts the wrong        default command first
                      process                 

  Using `latest`          Updates can change      Select and maintain
  everywhere              behavior unexpectedly   intentional version
                                              tags

  Copying all files into  Secrets, caches, and    Create a suitable
  an image                large folders may be    `.dockerignore`
                      included                

  Running as root         Increases impact if the Use a non-root runtime
  unnecessarily           application is          user where supported
                      compromised             

  Exposing database ports Increases attack        Keep databases internal
  publicly                surface                 unless access is
                                              required

  Incorrect YAML          Compose cannot parse    Use spaces
  indentation             the file                consistently; do not
                                              use tabs

  Assuming `EXPOSE`       `EXPOSE` is             Configure `ports:` in
  publishes a port        documentation, not host Compose or `-p` in
                      port publishing         `docker run`

  Using an Alpine image   Native dependencies may Test the chosen base
  without checking        not work                image with the real
  compatibility                                   application
---- 

---- 

# 12. Security and Production Checklist

Before using generated configuration in production, review these items.

## Dockerfile checklist

-   \[ ] Use a maintained and appropriate base image.
-   \[ ] Select an intentional image version.
-   \[ ] Use a `.dockerignore` file.
-   \[ ] Do not copy `.env` files or credentials into the image.
-   \[ ] Install only required dependencies.
-   \[ ] Use multi-stage builds where they provide a real benefit.
-   \[ ] Run as a non-root user where practical and supported.
-   \[ ] Avoid unnecessary packages and tools in the runtime image.
-   \[ ] Make sure the startup command is correct.
-   \[ ] Confirm the application listens on the intended interface and
	port.
-   \[ ] Scan and update images according to the organization's security
	process.

## Compose checklist

-   \[ ] Use meaningful service names.
-   \[ ] Publish only the ports that need host access.
-   \[ ] Keep database and cache services internal when possible.
-   \[ ] Persist important data using volumes.
-   \[ ] Keep credentials out of source control.
-   \[ ] Use health checks for services where meaningful.
-   \[ ] Use dependency conditions carefully.
-   \[ ] Select suitable restart policies.
-   \[ ] Define resource limits where supported and required by the
	deployment environment.
-   \[ ] Plan database backups and test restoration.
-   \[ ] Plan image updates and rollback.
-   \[ ] Use TLS and an appropriate reverse proxy for public services.
-   \[ ] Review logs for sensitive information.
-   \[ ] Document the deployment and recovery procedure.

A generated Dockerfile or Compose file is not automatically
production-ready. Production readiness also depends on application
behavior, secrets management, backups, monitoring, networking, access
control, patching, and operational procedures.

---- 

# 13. Recommended Workflow for Using Both Websites

Use the following process when containerizing a new application.

## Phase 1: Understand the application

1.  Inspect the project repository.
2.  Identify the language and framework.
3.  Find the dependency manifest and lock file.
4.  Identify the build and startup commands.
5.  Confirm the internal listening port.
6.  Identify database, cache, queue, and storage requirements.
7.  Identify required environment variables.
8.  Decide which services need persistent storage.

## Phase 2: Generate the Dockerfile

1.  Open the EaseCloud Dockerfile Generator.
2.  Select the project language.
3.  Choose a compatible base image.
4.  Set the working directory.
5.  Enter the internal application port.
6.  Enter the actual build command, if needed.
7.  Enter the actual startup command.
8.  Generate and inspect the Dockerfile.
9.  Save it as `Dockerfile` in the project root.
10. Add a `.dockerignore` file.
11. Build the image locally and resolve any errors.

## Phase 3: Generate the Compose file

1.  Open the DevTools Docker Compose Builder.
2.  Add the application service.
3.  Configure the application image or manually add a `build:` block.
4.  Add database and cache services if required.
5.  Configure host ports only where needed.
6.  Configure persistent volumes.
7.  Add environment variables.
8.  Add dependencies and restart policies.
9.  Generate the Compose YAML.
10. Review and manually add health checks, networks, or advanced
	settings if needed.
11. Save as `compose.yaml`.

## Phase 4: Configure secrets and validate

1.  Create a `.env` file for local environment values.
2.  Add `.env` to `.gitignore`.
3.  Run `docker compose config`.
4.  Build and start with `docker compose up -d --build`.
5.  Check `docker compose ps`.
6.  Review logs with `docker compose logs -f`.
7.  Test the application from a browser or API client.
8.  Confirm database data persists after container recreation.
9.  Document how to start, stop, update, and back up the stack.

## Phase 5: Maintain the deployment

1.  Track the image versions in use.
2.  Update images in a controlled manner.
3.  Test updates before production rollout.
4.  Back up persistent data.
5.  Monitor application and container health.
6.  Keep a rollback plan.
7.  Review credentials and access periodically.

---- 

# 14. Quick Command Reference

  Task                               Command
---- 
  Build an image from a Dockerfile   `docker build -t my-app:1.0 .`
  List local images                  `docker images`
  Run a container                    `docker run --rm -p 3000:3000 my-app:1.0`
  Start Compose stack                `docker compose up -d`
  Build and start Compose stack      `docker compose up -d --build`
  Stop Compose stack                 `docker compose down`
  List Compose services              `docker compose ps`
  View all service logs              `docker compose logs -f`
  View one service's logs            `docker compose logs -f api`
  Validate/render Compose file       `docker compose config`
  Pull newer image versions          `docker compose pull`
  Restart services                   `docker compose restart`
  Stop services                      `docker compose stop`
  Start stopped services             `docker compose start`
  List volumes                       `docker volume ls`
  List networks                      `docker network ls`

---- 

# 15. Final Comparison

---- 
  Feature                 EaseCloud Dockerfile    DevTools Docker Compose
                      Generator               Builder
---- 
  Main purpose            Generate instructions   Generate configuration
                      to build an application to run one or more
                      image                   services

  Main output             `Dockerfile`            `compose.yaml` or
                                              `docker-compose.yml`

  Main inputs             Language, base image,   Service name, image,
                      working directory,      ports, volumes,
                      port, build command,    environment, command,
                      start command           dependencies, restart
                                              policy

  Typical scope           One application image   An application stack

  Example                 Node.js API image       API + PostgreSQL +
                                              Redis

  Does it build/run       No; Docker builds the   No; Docker Compose runs
  containers by itself?   image                   the stack

  Can it use existing     The Dockerfile starts   Yes, each service can
  images?                 from a base image       reference an image

  Does it replace the     No                      No
  other tool?  -----------------------------------------------------------------------

## The simplest way to remember

-   **Dockerfile = How to build the image.**
-   **Docker image = The packaged application.**
-   **Docker container = The running instance.**
-   \*\*Docker Compose = How multiple containers and their configuration
	work together.\*\*

For a custom application with a database, the typical setup is one
Dockerfile for the application image and one Compose file for the
application and database services. For a stack made entirely from
existing images, a Compose file may be enough and no custom Dockerfile
is required.

---- 

# 16. Official Documentation and Tool References

-   EaseCloud Dockerfile Generator:
	https://www.easecloud.io/tools/code-generators/dockerfile-generator/
-   DevTools Docker Compose Builder:
	https://www.devtools.tools/docker-compose-builder
-   Dockerfile reference: https://docs.docker.com/reference/dockerfile/
-   Docker build best practices:
	https://docs.docker.com/build/building/best-practices/
-   Docker Compose documentation: https://docs.docker.com/compose/
-   Compose file reference:
	https://docs.docker.com/reference/compose-file/
-   Docker volumes: https://docs.docker.com/engine/storage/volumes/
-   Docker networking: https://docs.docker.com/engine/network/
-   Docker image best practices:
	https://docs.docker.com/build/building/best-practices/

**Note:** The generator interfaces can change over time. The field
descriptions in this guide reflect the pages reviewed while preparing
it; always compare the live interface and generated output before
deployment.
