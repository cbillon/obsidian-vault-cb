---
link: https://github.com/asciidoctor/docker-asciidoctor
site: GitHub
excerpt: ":ship: A Docker image for using the Asciidoctor toolchain to process
  AsciiDoc content - asciidoctor/docker-asciidoctor"
twitter: https://twitter.com/@github
slurped: 2026-12-03T07:04
title: "GitHub - asciidoctor/docker-asciidoctor: :ship: A Docker image for using
  the Asciidoctor toolchain to process AsciiDoc content"
---

## Asciidoctor Docker Container

[](https://github.com/asciidoctor/docker-asciidoctor#asciidoctor-docker-container)

## The environment

[](https://github.com/asciidoctor/docker-asciidoctor#the-environment)

## How to use it

[](https://github.com/asciidoctor/docker-asciidoctor#how-to-use-it)

Just run:

docker run -it -u $(id -u):$(id -g) -v <your directory>:/documents/ asciidoctor/docker-asciidoctor

or the following for [Podman](https://podman.io/):

podman run -it -v <your directory>:/documents/ docker.io/asciidoctor/docker-asciidoctor

Docker/Podman maps your directory with _/documents_ directory in the container.

|   |   |
|---|---|
|Note|You might need to add the option `:z` or `:Z` like `<your directory>:/documents/:z` or `<your directory>:/documents/:Z` if you are using SELinux. See [Docker docs](https://docs.docker.com/storage/bind-mounts/#configure-the-selinux-label) or [Podman docs](https://docs.podman.io/en/latest/markdown/podman-run.1.html#volume-v-source-volume-host-dir-container-dir-options).|

After you start the container, you can use Asciidoctor commands to convert AsciiDoc files that you created in the directory mentioned above. You can find several examples below.

- To run Asciidoctor on a basic AsciiDoc file:
    
    asciidoctor sample.adoc
    asciidoctor-pdf sample.adoc
    asciidoctor-epub3 sample.adoc
    
- To run AsciiDoc on an AsciiDoc file that contains diagrams:
    
    asciidoctor -r asciidoctor-diagram sample-with-diagram.adoc
    asciidoctor-pdf -r asciidoctor-diagram sample-with-diagram.adoc
    asciidoctor-epub3 -r asciidoctor-diagram sample-with-diagram.adoc
    
- To run AsciiDoc on an AsciiDoc file that contains latexmath and stem blocks:
    
    asciidoctor -r asciidoctor-mathematical sample-with-diagram.adoc
    asciidoctor-pdf -r asciidoctor-mathematical sample-with-diagram.adoc
    asciidoctor-epub3 -r asciidoctor-mathematical sample-with-diagram.adoc
    
- To use Asciidoctor Confluence:
    
    asciidoctor-confluence --host HOSTNAME --spaceKey SPACEKEY --title TITLE --username USER --password PASSWORD sample.adoc
    
- To use Asciidoctor reveal.js with local downloaded reveal.js:
    
    asciidoctor-revealjs sample-slides.adoc
    asciidoctor-revealjs -r asciidoctor-diagram sample-slides.adoc
    
- To use Asciidoctor reveal.js with online reveal.js:
    
    asciidoctor-revealjs -a revealjsdir=https://cdnjs.cloudflare.com/ajax/libs/reveal.js/3.9.2 sample-slides.adoc
    asciidoctor-revealjs -a revealjsdir=https://cdnjs.cloudflare.com/ajax/libs/reveal.js/3.9.2 -r asciidoctor-diagram sample-slides.adoc
    
- To convert files in batch:
    
    docker run --rm -u $(id -u):$(id -g) -v $(pwd):/documents/ asciidoctor/docker-asciidoctor asciidoctor-pdf index.adoc
    
    or:
    
    podman run --rm -v $(pwd):/documents/ docker.io/asciidoctor/docker-asciidoctor asciidoctor-pdf index.adoc
    

## How to contribute / do it yourself?

[](https://github.com/asciidoctor/docker-asciidoctor#how-to-contribute--do-it-yourself)