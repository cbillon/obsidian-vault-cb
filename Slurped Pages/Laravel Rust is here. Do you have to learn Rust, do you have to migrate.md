---
link: https://dev.to/redbeed/laravel-rust-is-here-do-you-have-to-learn-rust-do-you-have-to-migrate-1kej?utm_source=laravelnews&utm_medium=link&utm_campaign=laravelnews
byline: Chris Schön
site: DEV Community
date: 2026-12-03T14:43
excerpt: On December 1, 2026, Taylor Otwell announced the beta of Laravel Rust. On the same day, Spatie...
twitter: https://twitter.com/@redbeed
tags:
  - rust
  - ai
slurped: 2026-12-14T07:13
title: Laravel Rust is here. Do you have to learn Rust, do you have to migrate?
---

On December 1, 2026, Taylor Otwell [announced the beta of Laravel Rust](https://laravel.com/blog/introducing-laravel-for-rust). On the same day, Spatie [released 27 of their packages as Rust crates](https://spatie.be/blog/weve-brought-our-packages-to-rust). If you are sitting in front of your PHP project wondering what this means for you: here are the answers, once for developers and once for product owners.

One thing up front: we run a small agency in Germany and build client projects with Laravel and Drupal. We have not used Laravel Rust in a project yet. This is not a review of the framework. It is a sorting of the questions that are coming up right now.

## [](https://dev.to/redbeed/laravel-rust-is-here-do-you-have-to-learn-rust-do-you-have-to-migrate-1kej?utm_source=laravelnews&utm_medium=link&utm_campaign=laravelnews#the-short-version)The short version

- Laravel PHP stays. Otwell says so explicitly in his [letter to the community](https://laravel.com/blog/a-letter-to-the-laravel-community): it is not going into maintenance mode.
- Laravel Rust is a new, separate framework, and it is still a beta.
- You do not have to learn Rust to keep your job.
- Migrating a running application is not worth it today.
- What changes is the work itself: agents write more, people check and decide more.

## [](https://dev.to/redbeed/laravel-rust-is-here-do-you-have-to-learn-rust-do-you-have-to-migrate-1kej?utm_source=laravelnews&utm_medium=link&utm_campaign=laravelnews#what-was-actually-announced)What was actually announced

Laravel Rust is not an update and not a port. It is its own framework built on Axum and Tokio that takes over the Laravel conventions you know: routing, auth, models, queues, mail. According to the announcement it is close to feature parity with Laravel PHP. The stable release is planned after six to eight weeks of feedback, so roughly mid to late January 2027. One day later, on December 2, Laravel Go followed as a second new framework in beta.

Two details are worth reading carefully. The 18x speed figure comes from Laravel's own internal benchmarks. And the Spatie crates are at version 0.1.0. They were ported with AI, and the team says openly that they are not Rust experts yet. Spatie plans to keep supporting the PHP packages for a very long time.

## [](https://dev.to/redbeed/laravel-rust-is-here-do-you-have-to-learn-rust-do-you-have-to-migrate-1kej?utm_source=laravelnews&utm_medium=link&utm_campaign=laravelnews#for-developers-do-i-have-to-learn-rust-now)For developers: do I have to learn Rust now?

No. Your Laravel knowledge has not lost its value, and your project will run tomorrow exactly as it did yesterday.

The reason is in Spatie's own post: AI makes switching between languages easier. If that is true, learning a language in advance pays off less than it used to. What gains value is what holds in every language: knowing how an application has to be structured, where data is allowed to go, and how to tell that something is wrong.

If you are curious, try the beta on a small project of your own. Not on a client project.

## [](https://dev.to/redbeed/laravel-rust-is-here-do-you-have-to-learn-rust-do-you-have-to-migrate-1kej?utm_source=laravelnews&utm_medium=link&utm_campaign=laravelnews#why-does-ai-get-along-with-rust-so-well)Why does AI get along with Rust so well?

The question is probably the wrong way round. Language models have seen far more PHP, JavaScript and Python than Rust. The advantage is less in the writing and more in the feedback. The Rust compiler is strict. What does not fit does not build, and the error message says fairly precisely why. An agent can keep working against that until it is right.

That is also how Laravel explains the move. The assumption: application code will increasingly be neither written nor read by humans. Then compilers and conventions have to catch what used to surface in review. In Laravel Rust the compiler checks things like column names, relationships and validation. Every new application also ships with skills that show coding agents how to write and test in this framework.

But the argument does not apply to Rust alone. You can give your agent the same kind of feedback in PHP.

## [](https://dev.to/redbeed/laravel-rust-is-here-do-you-have-to-learn-rust-do-you-have-to-migrate-1kej?utm_source=laravelnews&utm_medium=link&utm_campaign=laravelnews#what-you-can-do-in-your-php-project-this-week)What you can do in your PHP project this week

- Turn static analysis up one level and work through the errors.
- Add strict types where they are still missing.
- Set up the tests so an agent can run them with a single command.
- Write down the conventions of the project so the agent does not have to guess. Laravel Rust ships exactly that. In PHP you have to do it yourself.

This gets you most of what Rust is being praised for right now, without rewriting a single line.

## [](https://dev.to/redbeed/laravel-rust-is-here-do-you-have-to-learn-rust-do-you-have-to-migrate-1kej?utm_source=laravelnews&utm_medium=link&utm_campaign=laravelnews#for-product-owners-do-we-have-to-migrate)For product owners: do we have to migrate?

No. If someone asks you in the next meeting, you can put it like this:

- Our application is not outdated. Laravel PHP continues to be developed.
- Laravel Rust is a beta. You do not put a production application on that.
- A rewrite costs budget and brings new bugs. In the best case you end up with the same application.

Three questions you can ask your team or your agency instead:

1. Where is our application slow today, and has that been measured? Usually it is database queries and caching, rarely the language.
2. Which checks run automatically before code goes live?
3. Do we use AI agents in development, and what catches their mistakes?

Laravel Rust only becomes a topic for a new project with real load or many concurrent connections. Even then only after the stable release, and only if there is someone who can still maintain it in two years.

## [](https://dev.to/redbeed/laravel-rust-is-here-do-you-have-to-learn-rust-do-you-have-to-migrate-1kej?utm_source=laravelnews&utm_medium=link&utm_campaign=laravelnews#is-this-a-sign)Is this a sign?

A little over a year ago, Laravel taught AI agents PHP with [Boost](https://laravel.com/blog/announcing-laravel-boost). Now Laravel is rebuilding a framework so that it fits agents. First in Rust, one day later in Go. In his letter, Taylor Otwell calls the language an "implementation detail".

The sign is probably not Rust. The sign is that the language is becoming interchangeable.

What that could mean for teams, product owners and agencies is a thought experiment of its own. It is in part two: [What if the programming language becomes interchangeable?](https://redbeed.com/en/blog/programming-language-interchangeable-thought-experiment)

## [](https://dev.to/redbeed/laravel-rust-is-here-do-you-have-to-learn-rust-do-you-have-to-migrate-1kej?utm_source=laravelnews&utm_medium=link&utm_campaign=laravelnews#what-is-really-shifting)What is really shifting

More important than the language is how both of these came to be. By his own account, Otwell built Laravel Rust in about two months with coding agents. Spatie gave the agent the code, the docs and the tests, and then mainly reviewed the public interfaces.

The agents wrote. The humans decided what gets built and what is good enough. The developer becomes more of a conductor. Typing loses value, judgment gains value. For product owners that means: the question to a team will soon be less "how fast do you write" and more "how do you check".

---

_This is the English version of a post from our agency blog. German original: [redbeed.com/blog/laravel-rust-umstellen-oder-nicht](https://redbeed.com/blog/laravel-rust-umstellen-oder-nicht)_