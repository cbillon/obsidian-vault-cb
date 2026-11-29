---
link: https://docs.docker.com/compose/how-tos/use-secrets/
byline: Docker Inc
site: Docker Inc
date: 2026-08-13T12:54
excerpt: Learn how to securely manage runtime and build-time secrets in Docker Compose.
twitter: https://twitter.com/@docker_docs
tags:
  - docker-compose
  - secret
  - docker
slurped: 2026-11-14T19:41
title: Manage secrets securely in Docker Compose
---

A secret is any piece of data, such as a password, certificate, or API key, that shouldn’t be transmitted over a network or stored unencrypted in a Dockerfile or in your application’s source code.

Docker Compose provides a way for you to use secrets without having to use environment variables to store information. If you’re injecting passwords and API keys as environment variables, you risk unintentional information exposure. Services can only access secrets when explicitly granted by a `secrets` attribute within the `services` top-level element.

Environment variables are often available to all processes, and it can be difficult to track access. They can also be printed in logs when debugging errors without your knowledge. Using secrets mitigates these risks.

Secrets are mounted as a file in `/run/secrets/<secret_name>` inside the container.

> Secrets are supported on Linux containers only. Compose delivers each secret by bind-mounting a single file into the container, and Windows containers support bind-mounting directories only.

Getting a secret into a container is a two-step process. First, define the secret using the [top-level secrets element in your Compose file](https://docs.docker.com/reference/compose-file/secrets/). Next, update your service definitions to reference the secrets they require with the [secrets attribute](https://docs.docker.com/reference/compose-file/services/#secrets). Compose grants access to secrets on a per-service basis.

Unlike the other methods, this permits granular access control within a service container via standard filesystem permissions.

### [Single-service secret injection](#single-service-secret-injection)

In the following example, the frontend service is given access to the `my_secret` secret. In the container, `/run/secrets/my_secret` is set to the contents of the file `./my_secret.txt`.

### [Multi-service secret sharing and password management](#multi-service-secret-sharing-and-password-management)

In the advanced example above:

- The `secrets` attribute under each service defines the secrets you want to inject into the specific container.
- The top-level `secrets` section defines the variables `db_password` and `db_root_password` and provides the `file` that populates their values.
- The deployment of each container means Docker creates a bind mount under `/run/secrets/<secret_name>` with their specific values.

> The `_FILE` environment variables demonstrated here are a convention used by some images, including Docker Official Images like [mysql](https://hub.docker.com/_/mysql) and [postgres](https://hub.docker.com/_/postgres).

### [Build secrets](#build-secrets)

In the following example, the `npm_token` secret is made available at build time. Its value is taken from the `NPM_TOKEN` environment variable.

- [Familiarize yourself with Compose's trust model](https://docs.docker.com/compose/trust-model/)
- [Secrets top-level element](https://docs.docker.com/reference/compose-file/secrets/)
- [Secrets attribute for services top-level element](https://docs.docker.com/reference/compose-file/services/#secrets)
- [Build secrets](https://docs.docker.com/build/building/secrets/)