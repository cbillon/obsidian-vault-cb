---
link: https://redbeed.com/en/blog/programming-language-interchangeable-thought-experiment
site: redbeed.
date: 2026-12-10T07:41
excerpt: Laravel now exists in PHP, Rust and Go. For one article, let us assume the language really is just a detail. What does that mean for developers, product owners and agencies?
twitter: https://twitter.com/@redbeed
tags:
  - rust
  - ai
  - web
  - development
slurped: 2026-12-14T07:19
title: "Thought experiment: what if the programming language becomes interchangeable?"
---

A few days ago we [answered the practical questions about Laravel Rust](https://redbeed.com/en/blog/laravel-rust-learn-rust-or-migrate). The short version: nobody has to migrate. This article is the opposite of practical. It is a thought experiment, and everything after the first section is speculation.

## The assumption

On December 1, 2026, [Laravel Rust](https://laravel.com/blog/introducing-laravel-for-rust) arrived, and one day later Laravel Go. In his [letter to the community](https://laravel.com/blog/a-letter-to-the-laravel-community), Taylor Otwell calls the language an “implementation detail”. He built Laravel Rust in about two months, by his own account with up to 40 agents working at the same time. Along the way the agents built and tore down more than 100 complete applications to test the framework. In parallel, Spatie [ported 27 packages to Rust with AI](https://spatie.be/blog/weve-brought-our-packages-to-rust).

Let us assume this is not a special case. Let us assume that in a few years an application can be moved from one language to another at reasonable cost, as long as tests and documentation are good. What follows from that?

## For developers: what goes on the CV then?

“PHP developer” describes a tool today. If the tool becomes swappable, the label says less. What remains is what already made the difference before: understanding the client’s domain, cutting an application into sensible parts, and recognising whether a result is correct.

One detail from the Spatie announcement matters more than it looks. The agent was given the tests and the docs. Without both, the port could not have been verified. In the thought experiment, tests turn from a tedious duty into the thing that makes an application movable in the first place.

That this does not make all knowledge of the technology underneath obsolete is covered further down.

## For product owners: how do you choose the stack then?

Today, often by what the team knows and who you can find on the market. In the experiment other things count: how well can you check what the agent built? What does it cost to run? How fast does feedback arrive?

That does not automatically favour Rust. Laravel’s own numbers show the price too: a cold build took a median of just over three minutes for Rust and 27 seconds for PHP. If you build a hundred times a day, you notice.

The bigger change would be a different one. A stack decision today holds for ten years. In the experiment it becomes reversible. You could start with the simplest stack and switch when the load demands it.

## For agencies: what do we sell then?

“We are a Laravel and Drupal agency.” That is how we describe ourselves too. In the experiment that sentence tells a client less than it does today.

What is left is harder to put on a website: understanding the client’s business, taking responsibility for operations and security, being able to say when something is done and when it is not.

And there is an uncomfortable side. If porting becomes cheap, switching agencies becomes easier too. Client retention along the lines of “only we understand this code” disappears. For clients that would be good. For agencies it means clients have to stay for better reasons.

## Where the experiment tips over

### Responsibility

When something breaks at night, a human has to understand what happened. This is where the developer comes back in the old role.

Agents still make mistakes. Worse than the mistake itself is when the agent does not understand it, or explains it wrongly while sounding convinced. Another prompt does not help then. What helps is someone who knows how a request travels through the application, what the database is doing right now and why the disk is full. You cannot look that understanding up while things are on fire. You have it or you do not.

A comparison from around the house: just because I can replace a light switch does not mean I should open the fuse box. The switch is the visible work. The fuse box is where it is decided whether the house is safe. Agents make replacing switches very cheap. Someone still has to understand the box.

For the thought experiment that means: the language may become interchangeable, the understanding underneath does not. And liability cannot be handed to an agent anyway.

### Legacy systems

Most software has grown over years and has few tests. Without tests there is no safe port, no matter how good the agent is.

### Everything around it

A language is also its ecosystem: packages, hosting, fifteen years of experience with failure. The Spatie crates are at 0.1.0, and the team says itself that they are not Rust experts yet.

### We may be wrong

A year ago we would not have predicted Laravel in Rust.

One thing holds either way, whether the experiment works out or not: good tests and well-kept docs pay off in both worlds. You can start on that today.