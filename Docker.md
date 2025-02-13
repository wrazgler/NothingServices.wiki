# [Docker](https://www.docker.com)
## [Dockerfile](https://docs.docker.com/build/concepts/dockerfile/)
| Instruction                                                                                                 | Description                                                                                                                                                                                          |
|-------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`FROM <image>`](https://docs.docker.com/reference/dockerfile/#from)                                        | Defines a base for your image.                                                                                                                                                                       |
| [`WORKDIR <directory>`](https://docs.docker.com/reference/dockerfile/#workdir)                              | Sets the working directory for any RUN, CMD, ENTRYPOINT, COPY, and ADD instructions that follow it in the Dockerfile.                                                                                |
| [`ARG <name>[=<default value>]`](https://docs.docker.com/reference/dockerfile/#arg)                         | Defines a variable that users can pass at build-time to the builder with the docker build command using the --build-arg <varname>=<value> flag.                                                      |
| [`ENV <key>=<value> ...`](https://docs.docker.com/reference/dockerfile/#env)                                | Sets the environment variable <key> to the value <value>.                                                                                                                                            |
| [`EXPOSE <port> [<port>/<protocol>...]`](https://docs.docker.com/reference/dockerfile/#expose)              | Informs Docker that the container listens on the specified network ports at runtime.                                                                                                                 |
| [`COPY <src> <dest>`](https://docs.docker.com/reference/dockerfile/#copy)                                   | Copies new files or directories from <src> and adds them to the filesystem of the container at the path <dest>.                                                                                      |
| [`RUN <command>`](https://docs.docker.com/reference/dockerfile/#run)                                        | Executes any commands in a new layer on top of the current image and commits the result. RUN also has a shell form for running commands.                                                             |
| [`CMD <command>`](https://docs.docker.com/reference/dockerfile/#cmd)                                        | Lets you define the default program that is run once you start the container based on this image. Each Dockerfile only has one CMD, and only the last CMD instance is respected when multiple exist. |
| [`ENTRYPOINT ["executable", "param1", "param2"]`](https://docs.docker.com/reference/dockerfile/#entrypoint) | Configure a container that will run as an executable.                                                                                                                                                |
| [`VOLUME ["/data"]`](https://docs.docker.com/reference/dockerfile/#volume)                                  | creates a mount point with the specified name and marks it as holding externally mounted volumes from native host or other containers.                                                               |
## [docker login](https://docs.docker.com/reference/cli/docker/login/)
```shell
docker login --username <username>
```
## [docker network create](https://docs.docker.com/reference/cli/docker/network/create/)
```shell
docker network create --detach bridge nothing_services_network
```
## [docker network remove](https://docs.docker.com/reference/cli/docker/network/rm/)
```shell
docker network remove --force nothing_services_network
```
## [docker build](https://docs.docker.com/reference/cli/docker/build-legacy/)
```shell
docker build . --file Dockerfile --tag nothing_services
```
## [docker run](https://docs.docker.com/engine/containers/run/)
```shell
docker run --detach \
       --name nothing_services \
       --network=nothing_services_network \
       --publish 8300:8300 \
       --publish 8400:8400 \
       --env ASPNETCORE_HTTP_PORTS=8300 \
       --env ASPNETCORE_HTTPS_PORTS=8400 \
       nothing_services
``` 
## [docker image remove](https://docs.docker.com/reference/cli/docker/image/rm/)
```shell
docker image remove --force nothing_services
```
## [docker-compose build](https://docker-docs.uclv.cu/compose/reference/build/)
```shell
docker compose --file docker-compose.yml build
```
## [docker-compose up](https://docker-docs.uclv.cu/compose/reference/up/)
```shell
docker compose --file docker-compose.yml up --detach
```
## [docker-compose down](https://docker-docs.uclv.cu/compose/reference/down/)
```shell
docker compose --file docker-compose.yml down --volumes --rmi all 
```
## [docker container remove](https://docs.docker.com/reference/cli/docker/container/rm/)
```shell
docker container remove --force --volumes nothing_services
```
## [docker volume remove](https://docs.docker.com/reference/cli/docker/volume/rm/)
```shell
docker volume remove --force nothing_services
```
## [Официальные .NET-образы Docker](https://learn.microsoft.com/ru-ru/dotnet/architecture/microservices/net-core-net-framework-containers/official-net-docker-images)
| Изображения                      | Комментарии                                                                                                    |
|----------------------------------|----------------------------------------------------------------------------------------------------------------|
| mcr.microsoft.com/dotnet/aspnet  | ASP.NET Core только со средой выполнения и оптимизацией ASP.NET Core в Linux и Windows (для разных архитектур) |
| mcr.microsoft.com/dotnet/sdk     | .NET 8 с пакетами SDK, включенными в Linux и Windows (с несколькими арками)                                    |
## [Официальные Postgres Docker](https://hub.docker.com/_/postgres)
```shell
docker run --detach \
       --name postgres_db \
       --publish 5432:5432 \
       --env POSTGRES_DB=postgres_db \
       --env POSTGRES_USER=postgres \
       --env POSTGRES_PASSWORD=postgres \
       --volume postgres_db:/var/lib/postgres_db \
       postgres
```
```csharp
services:
  postgres:
    image: postgres
    environment:
      POSTGRES_DB: "postgres_db"
      POSTGRES_USER: "postgres"
      POSTGRES_PASSWORD: "postgres"
    ports:
      - "5432:5432"
    volumes:
      - postgres_db:/var/lib/postgres_db
```
## [Востановить базу данных в контейнере Docker](https://www.postgresql.org/docs/current/app-pgrestore.html)
```
docker exec --interactive postgres pg_restore \
       --verbose \
       --clean \
       --create \
       --no-acl \
       --no-owner \
       --host=localhost \
       --username=postgres \
       --dbname=postgres_db \
       < /File/Path/FileName.FileExtension
```