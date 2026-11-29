---
link: https://medium.com/@Mohammed_Ehab/install-composer-packages-with-docker-from-github-private-repo-314aebabaab9
byline: Mohammed Ehab
site: Medium
date: 2023-10-20T14:33
excerpt: Learn how to securely install Composer packages from private GitHub
  repositories during PHP Laravel image building. This article guides you
  through the process of authenticating, optimizing, and safeguarding your
  credentials for efficient Laravel project development.
twitter: https://twitter.com/@Medium
slurped: 2026-11-20T08:00
title: Install Composer packages with docker From GitHub private repo
---

[

![Mohammed Ehab](https://miro.medium.com/v2/resize:fill:64:64/1*fbfZE42LtVAoENeBnhzZ9g.jpeg)



](https://medium.com/@Mohammed_Ehab?source=post_page---byline--314aebabaab9------------------------------------------)

2 min read

Oct 20, 2023

--

Press enter or click to view image in full size

Greetings,

in this article, we’ll discuss how Composer package manager of Laravel “PHP” can install manually created package that is stored in private github repo.  
not just this, but also how composer will do this while building PHP docker image.

in order to do this, you need to understand that there are several ways to give composer the token of GitHub to download the package, all the ways can be found here:

[https://getcomposer.org/doc/articles/authentication-for-private-packages.md](https://getcomposer.org/doc/articles/authentication-for-private-packages.md)

now to make composer install this package during building an container image, you need to path it as argument.  
Well, You can still add the credentials in composer.phar following the above link instructions, but the best way for security is to pass it as env var during build, so it’s not stored as env in image and can be retrieved when an container is run from that image.

first we choose the base image:

FROM php:latest

and this is optional to choose the workingdir  
# note that if the directory doesn’t exist, docker creates it.

WORKDIR #/your/desired/directory

now define the argument of composer with fake token (we w’ll override the value of building command )and define it as env as well

ARG COMPOSER_AUTH='{"github-oauth":{"github.com":"TempToken"}}'  
ENV COMPOSER_AUTH=${COMPOSER_AUTH}

note that the value is still written in JSON as the composer instead of taking the value and stores it in ENV_VARS and use it during build. We do it directly

why can’t we just simply add it as ENV directly?  
Well, Basically because according to docker cli commands till the date where is article was written in (2023), no option to override ENV_VARS or even pass it during build. you can do it via dockerfile or after run by several ways. but you can do so with Argument via — build-argument flag , hence we chose it.

later we copy files and so on and and other commands:

COPY #data #to directory  
#<command>  
#<command>

the step of installing composer packages:

RUN composer install - <options>

to override the value during build”

docker build --build-argument COMPOSER_AUTH='{"github-oauth":{"github.com":"YourRealToken"}}' -t <tag> <path to dockerfile> -f <name of dockerfile>

by following this, you gave composer access to the github repo of package using PAT.

you can modify the values accoring to yours or the value of **COMPOSER_AUTH** if the package is stored in somewhere else like bitbucket or gitlab or anywhere else compining information of article and the data in the provided webiste of composer above.

thanks and please leave a like if the article was helpful for you.

have a great day !!