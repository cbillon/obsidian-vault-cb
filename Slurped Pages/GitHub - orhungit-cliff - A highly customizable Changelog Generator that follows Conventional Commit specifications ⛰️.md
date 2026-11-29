---
link: https://github.com/orhun/git-cliff
site: GitHub
excerpt: A highly customizable Changelog Generator that follows Conventional
  Commit specifications ⛰️  - orhun/git-cliff
twitter: https://twitter.com/@github
slurped: 2026-11-25T16:19
title: "GitHub - orhun/git-cliff: A highly customizable Changelog Generator that
  follows Conventional Commit specifications ⛰️"
---

[![](https://raw.githubusercontent.com/orhun/git-cliff/main/website/static/img/git-cliff-logo.png)](https://git-cliff.org/)  
[![](https://camo.githubusercontent.com/e393f51aa1cae44a0b110e7cd8c98a3224ce57ea0d5b59d0c315379dda57b3dc/68747470733a2f2f696d672e736869656c64732e696f2f6769746875622f762f72656c656173652f6f7268756e2f6769742d636c6966663f7374796c653d666c6174266c6162656c436f6c6f723d31433243324526636f6c6f723d433936333239266c6f676f3d476974487562266c6f676f436f6c6f723d7768697465)](https://github.com/orhun/git-cliff/releases) [![](https://camo.githubusercontent.com/d2b836f82e701724091a33fb29170ba77c5858dbb9b8c4240bf8cf1c89f38fe9/68747470733a2f2f696d672e736869656c64732e696f2f6372617465732f762f6769742d636c6966663f7374796c653d666c6174266c6162656c436f6c6f723d31433243324526636f6c6f723d433936333239266c6f676f3d52757374266c6f676f436f6c6f723d7768697465)](https://crates.io/crates/git-cliff/) [![](https://camo.githubusercontent.com/25e06611264189331f14a5b8a04436fc4112e7df17fa8013f83124c78cc7dc2b/68747470733a2f2f696d672e736869656c64732e696f2f636f6465636f762f632f67682f6f7268756e2f6769742d636c6966663f7374796c653d666c6174266c6162656c436f6c6f723d31433243324526636f6c6f723d433936333239266c6f676f3d436f6465636f76266c6f676f436f6c6f723d7768697465)](https://codecov.io/gh/orhun/git-cliff)  
[![](https://camo.githubusercontent.com/80b91668ee5bf6900d1a490aed7d706ce98fbd7e473a4f14a0742f2ca6b4cc63/68747470733a2f2f696d672e736869656c64732e696f2f6769746875622f616374696f6e732f776f726b666c6f772f7374617475732f6f7268756e2f6769742d636c6966662f63692e796d6c3f7374796c653d666c6174266c6162656c436f6c6f723d31433243324526636f6c6f723d424543354339266c6f676f3d476974487562253230416374696f6e73266c6f676f436f6c6f723d424543354339)](https://github.com/orhun/git-cliff/actions?query=workflow%3A%22Continuous+Integration%22) [![](https://camo.githubusercontent.com/58e07621661678a62094f466c8d2e9eee1a4dbab33a53c2b6b479c8e12ce76d8/68747470733a2f2f696d672e736869656c64732e696f2f6769746875622f616374696f6e732f776f726b666c6f772f7374617475732f6f7268756e2f6769742d636c6966662f63642e796d6c3f7374796c653d666c6174266c6162656c436f6c6f723d31433243324526636f6c6f723d424543354339266c6f676f3d476974487562253230416374696f6e73266c6f676f436f6c6f723d424543354339266c6162656c3d6465706c6f79)](https://github.com/orhun/git-cliff/actions?query=workflow%3A%22Continuous+Deployment%22) [![](https://camo.githubusercontent.com/a9f60c91562fd72fb0fa35b7f1f407dfe2939735c23125413898582d832798b7/68747470733a2f2f696d672e736869656c64732e696f2f6769746875622f616374696f6e732f776f726b666c6f772f7374617475732f6f7268756e2f6769742d636c6966662f646f636b65722e796d6c3f7374796c653d666c6174266c6162656c436f6c6f723d31433243324526636f6c6f723d424543354339266c6162656c3d646f636b6572266c6f676f3d446f636b6572266c6f676f436f6c6f723d424543354339)](https://hub.docker.com/r/orhunp/git-cliff) [![](https://camo.githubusercontent.com/fb46644e1a9c2e74818f855a3781fea44fcabe25d8c5e14578c12b4f3f5da6c4/68747470733a2f2f696d672e736869656c64732e696f2f646f637372732f6769742d636c6966662d636f72653f7374796c653d666c6174266c6162656c436f6c6f723d31433243324526636f6c6f723d424543354339266c6f676f3d52757374266c6f676f436f6c6f723d424543354339)](https://docs.rs/git-cliff-core/)  

#### [Documentation](https://git-cliff.org/docs) | [Website](https://git-cliff.org/)

[](https://github.com/orhun/git-cliff#--documentation---website)

**git-cliff** can generate [changelog](https://en.wikipedia.org/wiki/Changelog) files from the [Git](https://git-scm.com/) history by utilizing [conventional commits](https://git-cliff.org/docs/configuration/git#conventional_commits) as well as regex-powered [custom parsers](https://git-cliff.org/docs/configuration/git#commit_parsers). The [changelog template](https://git-cliff.org/docs/category/templating) can be customized with a [configuration file](https://git-cliff.org/docs/configuration) to match the desired format.

[![animation](https://raw.githubusercontent.com/orhun/git-cliff/main/website/static/img/git-cliff-anim.gif)](https://raw.githubusercontent.com/orhun/git-cliff/main/website/static/img/git-cliff-anim.gif)

## Documentation

[](https://github.com/orhun/git-cliff#documentation)

Learn how to use **git-cliff** from the [official documentation](https://git-cliff.org/docs).

- [Installation](https://git-cliff.org/docs/installation/)
- [Usage](https://git-cliff.org/docs/usage/examples)
- [Configuration](https://git-cliff.org/docs/configuration)
- [Templating](https://git-cliff.org/docs/category/templating)

You can also check out the blog posts written by the community:

- [An introduction to git-cliff for release management](https://substack.evancarroll.com/p/git-cliff-for-automated-release-management): Learn how to automate your software releases
- [Git-cliff and monorepos](https://substack.evancarroll.com/p/git-cliff-and-monorepos): An introduction to the monorepo capabilities of git-cliff
- [git-cliff: The Smart Way to Handle Changelogs](https://medium.com/@toniomasotti/git-cliff-96449950db48)

## In The Media

[](https://github.com/orhun/git-cliff#in-the-media)

- [Turning Git commits into changelog with git-cliff](https://www.youtube.com/watch?v=RWh8qbiLRts) - RustLab 2023 (Talk)
- [An Interview with Orhun of git-cliff](https://console.substack.com/p/console-141) - Console #141 (Newsletter)
- [KaiCode Open Source Festival 2024](https://www.kaicode.org/2024.html) (Second place winner)

## Editor Support

[](https://github.com/orhun/git-cliff#editor-support)

- [git-cliff.el](https://github.com/liuyinz/git-cliff.el) - Generate, update and release changelog in Emacs

## Similar/Related Projects

[](https://github.com/orhun/git-cliff#similarrelated-projects)

- [git-journal](https://github.com/saschagrunert/git-journal) - The Git Commit Message and Changelog Generation Framework
- [clog-cli](https://github.com/clog-tool/clog-cli) - Generate beautiful changelogs from your Git commit history
- [relnotes](https://crates.io/crates/relnotes) - A tool to automatically generate release notes for your project.
- [cocogitto](https://github.com/oknozor/cocogitto) - A set of CLI tools for the conventional commit and semver specifications.
- [cliff-jumper](https://github.com/favware/cliff-jumper) - A NodeJS CLI tool that combines git-cliff and [conventional-recommended-bump](https://github.com/conventional-changelog/conventional-changelog/tree/master/packages/conventional-recommended-bump) to semantically bump a NodeJS package and generate a git-cliff powered changelog.
- [release-plz](https://github.com/MarcoIeni/release-plz) - Release Rust packages from CI.
- [git-changelog-command-line](https://github.com/tomasbjerre/git-changelog-command-line) - Generate changelog and determine next version with conventional commits.
- [git-changelog](https://github.com/pawamoy/git-changelog): Automatic Changelog generator using Jinja2 templates.
