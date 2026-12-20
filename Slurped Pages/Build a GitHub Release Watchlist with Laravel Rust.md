---
link: https://laravel-news.com/laravel-rust-github-release-watchlist
byline: Yannick Lyn Fatt
site: Laravel News
date: 2026-12-14T15:00
excerpt: Build a GitHub release watchlist for Laravel Rust and two packages.
  Decode JSON into Rust structs, render a view, and fake HTTP requests in a
  test.
twitter: https://twitter.com/@ylynfatt
slurped: 2026-12-15T07:06
title: Build a GitHub Release Watchlist with Laravel Rust
---

Like many of you, I've heard about Rust plenty of times over the years. Every so often, I'd read about teams rewriting parts of an app in Rust and getting faster responses or using less memory. PHP and Laravel were working well for me, so I never felt much need to try Rust myself.

When Laravel [announced its Rust framework](https://laravel-news.com/laravel-rust), I kept reading the posts and comments that followed on social media. A small Laravel app felt like a good way to try Rust. I already knew how I'd build it in PHP and was curious how much of that would carry over.

I picked a GitHub release watchlist. It was small enough for a first Rust project, and I could see myself using it. I'd have one page with the tag and date of the latest GitHub release for each repo, plus a link to the notes.

If you came for benchmarks, I can confirm the watchlist tracks exactly three repos. You might even build it before `composer update` finishes, with time left to crab-walk to the kitchen (just kidding).

The first repo we'll track is [`laravel/rust`](https://github.com/laravel/rust/releases), the starter the Laravel CLI uses for new Rust apps. I also added two Rust ports of Laravel PHP packages to the list. Spatie's [Permission package](https://github.com/spatie/laravel-permission-rust) handles roles and permissions, and [Fuse](https://laravel-news.com/fuse-for-laravel-rust-and-laravel-go-circuit-breakers-for-queue-jobs) is the circuit breaker Harris Raftopoulos created for queue jobs and later ported to Rust.

I'm still learning what good Rust looks like in a Laravel app. If you're a Rustacean 🦀 and spot something you'd write differently, I'd love to hear how. Just go easy with the pincers.

## Create the Laravel Rust app

These examples use Laravel Rust 0.3.0. You'll need Rust 1.99 or later, Node.js, Git, and the [Laravel CLI](https://laravel-news.com/laravel-cli). If you're setting up Rust for the first time, the [Laravel Rust installation guide](https://laravel.com/rust/docs) covers the tools you'll need to create the project.

laravel new release-watchlist --rust
cd release-watchlist

The starter stores [sessions in a database](https://laravel.com/rust/docs/session#configuration) and uses PostgreSQL by default. For this walkthrough, set `SESSION_DRIVER=memory` in `.env`. Laravel keeps sessions in the web server process, and the watchlist gets its data from GitHub, so you can skip setting up a database or running migrations for Part 1.

## Fetch the latest release from GitHub

For each repo, we'll call [`GET /repos/{owner}/{repo}/releases/latest`](https://docs.github.com/en/rest/releases/releases?apiVersion=2022-11-28#get-the-latest-release) on the GitHub REST API. GitHub skips drafts and releases marked as prereleases. For these public repos, you can make the request without a token.

In Laravel PHP, I'd put the code for this page in a controller. In Laravel Rust, the route points to an [HTTP handler](https://laravel.com/rust/docs/handlers), an async function that returns a response.

I miss how quickly `php artisan make:controller` puts a new file in the right place. In Laravel Rust 0.3.0, I had to create the handler by hand, which was fine for a small app like this. I'm sure the Laravel team will add a handler generator in an upcoming release.

Create `src/http/handlers/watchlist.rs` next to the starter app's `welcome` handler.

use laravel::http::client;
use laravel::prelude::*;
use laravel::view::View;
use serde::{Deserialize, Serialize};

const REPOS: [&str; 3] = [
    "laravel/rust",
    "spatie/laravel-permission-rust",
    "harris21/laravel-fuse-rust",
];

#[derive(Deserialize, Serialize)]
struct Release {
    tag_name: String,
    published_at: String,
    html_url: String,
}

#[derive(Serialize)]
struct WatchlistRow {
    repo: &'static str,
    release: Option<Release>,
}

async fn latest_release(repo: &str) -> Result<Release, client::Error> {
    let url = format!("https://api.github.com/repos/{repo}/releases/latest");

    client::get(url)
        .accept("application/vnd.github+json")
        .timeout(3.seconds())
        .ensure_successful()
        .await?
        .json()
}

pub async fn index() -> View {
    let mut rows = Vec::new();

    for repo in REPOS {
        let release = match latest_release(repo).await {
            Ok(release) => Some(release),
            Err(error) => {
                tracing::warn!(repo, error = %error, "Could not load GitHub release");
                None
            }
        };
        rows.push(WatchlistRow { repo, release });
    }

    view("release-watchlist", data! { rows })
}

In `WatchlistRow`, [`&'static str`](https://doc.rust-lang.org/book/ch10-03-lifetime-syntax.html#the-static-lifetime) means `repo` borrows text that's valid for the whole time the program runs. Here, that text comes from the string literals in `REPOS`. [`Option<Release>`](https://doc.rust-lang.org/std/option/) is similar to `?Release` in PHP. The field holds `Some(release)` when the lookup succeeds or `None` when it fails.

Rust can check how I use these values before the app runs. If I try to read `tag_name` directly from an `Option<Release>` in Rust code, I get a compile error. I have to get the `Release` out of the `Option` first.

The call to the [Laravel Rust HTTP client](https://laravel.com/rust/docs/http-client) follows the same steps as `Http::get($url)->throw()->json()` in PHP. The return type of `latest_release` is [`Result<Release, client::Error>`](https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html). It gives us `Ok(release)` on success or `Err(error)` if the request or decoding fails.

In `.await?`, `.await` waits for the HTTP request to finish. If the request returns `Err`, the `?` returns that error from `latest_release` before `.json()` runs. On success, `?` takes the response out of `Ok`, and `.json()` decodes it into a `Release`, as specified by the function's return type. The `Deserialize` derive lets Serde read the three fields the page uses. If GitHub leaves out a required field, `.json()` returns an error.

A `503` also reaches the error branch because of `ensure_successful()`. The handler [logs the repo and the error](https://laravel.com/rust/docs/logging) before moving on to the next repo.

Add `pub mod watchlist;` to `src/http/handlers/mod.rs` so the routes module can use the new handler. If you're used to `routes/web.php`, the equivalent file here is `src/routes/web.rs`. Import `watchlist` there and point `/releases` at `watchlist::index`.

use laravel::prelude::*;

use crate::http::handlers::{watchlist, welcome};

pub fn routes(route: &mut Router) {
    route.get("/", welcome::show);
    route.get("/releases", watchlist::index);

    route.fallback(async || laravel::abort(404));
}

## Render the watchlist

Create `resources/views/release-watchlist.html`. The `{{ ... }}` expressions will look familiar if you've used Blade. Laravel Rust views use [Jinja](https://jinja.palletsprojects.com/) template syntax, rendered by [MiniJinja](https://docs.rs/minijinja). Here, `{% for %}` and `{% if %}` do the jobs of Blade's `@foreach` and `@if`.

<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Laravel Rust Release Watchlist</title>
</head>
<body>
    <h1>Laravel Rust Release Watchlist</h1>
    <ul>
        {% for row in rows %}
        <li>
            <strong>{{ row.repo }}</strong>
            {% if row.release %}
                <a href="{{ row.release.html_url }}">{{ row.release.tag_name }}</a>
                <time datetime="{{ row.release.published_at }}">
                    {{ row.release.published_at }}
                </time>
            {% else %}
                <span>Release unavailable</span>
            {% endif %}
        </li>
        {% endfor %}
    </ul>
</body>
</html>

The handler passes `rows` to the [view](https://laravel.com/rust/docs/views). `Serialize` makes each row's data available to the template, which can read fields like `row.release.tag_name`. When a row's release is `None`, the view shows `Release unavailable`.

The watchlist fetches releases in the handler and renders a plain HTML template, so `laravel serve` is enough. Start it and open `http://127.0.0.1:8000/releases`. Click a tag to open the release notes on GitHub. The date and time are shown in UTC, just as GitHub sends them.

For the full development setup, [`laravel dev`](https://laravel.com/rust/docs/development#running-your-application-locally) starts the web server, Vite, and a queue worker together. The starter's worker uses a database queue by default, which is another reason to stick with `laravel serve` for this example.

## Test the page with a fake GitHub response

The test covers what happens when one GitHub request fails. If you've used `Http::fake()` in Laravel PHP, [`client::fake()`](https://laravel.com/rust/docs/http-client#faking-responses) will feel familiar. Give Spatie Permission a `503` and each of the other two repos a release. The test checks that both tags still appear and that the Spatie row says `Release unavailable`.

Create `tests/watchlist.rs`.

use laravel::http::client;
use laravel::testing::prelude::*;

fn watchlist_app() -> Application {
    app::configure()
        .for_testing(env!("CARGO_MANIFEST_DIR"))
        .with_env("SESSION_DRIVER", "memory")
        .create()
}

#[laravel::test(app = watchlist_app)]
async fn the_watchlist_shows_releases_when_one_request_fails(app: Application) {
    let http = client::fake()
        .with(
            "api.github.com/repos/laravel/rust/releases/latest",
            json!({
                "tag_name": "v0.3.0",
                "published_at": "2026-12-08T19:51:04Z",
                "html_url": "https://github.com/laravel/rust/releases/tag/v0.3.0"
            }),
        )
        .with(
            "api.github.com/repos/spatie/laravel-permission-rust/releases/latest",
            503,
        )
        .with(
            "api.github.com/repos/harris21/laravel-fuse-rust/releases/latest",
            json!({
                "tag_name": "v0.2.0",
                "published_at": "2026-12-11T13:19:55Z",
                "html_url": "https://github.com/harris21/laravel-fuse-rust/releases/tag/v0.2.0"
            }),
        )
        .prevent_stray_requests();

    app.get("/releases").await.assert_ok().assert_see_in_order(&[
        "laravel/rust",
        "v0.3.0",
        "spatie/laravel-permission-rust",
        "Release unavailable",
        "harris21/laravel-fuse-rust",
        "v0.2.0",
    ]);

    http.assert_sent_count(3);
}

In this test, `watchlist_app` starts with in-memory sessions and skips refreshing the database. The fake takes care of all three GitHub calls, and `prevent_stray_requests()` blocks any URL not set up in the test. In Laravel PHP, I would use `php artisan test`, but here I run `cargo test --test watchlist` to build the Rust code and run the tests in `tests/watchlist.rs`.

## Cache releases for a shared deployment

Now, when you load `/releases`, it sends three requests that count against [GitHub's API rate limit](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api). You can reuse these results for five minutes. To try this locally, set `CACHE_STORE=memory`. If you have more than one instance, use a [shared cache](https://laravel.com/rust/docs/cache#configuration). With Redis, set `CACHE_STORE=redis` and make sure each instance uses the same `REDIS_URL`.

Replace the `latest_release` function in `src/http/handlers/watchlist.rs` with the version below.

async fn latest_release(repo: &str) -> laravel::Result<Release> {
    let key = format!("watchlist:release:{repo}");

    laravel::cache::remember(&key, 5.minutes(), async || {
        let url = format!("https://api.github.com/repos/{repo}/releases/latest");
        let release = client::get(url)
            .accept("application/vnd.github+json")
            .timeout(3.seconds())
            .ensure_successful()
            .await?
            .json()?;

        Ok(release)
    })
    .await
}

Each repository has its own cache key. When a lookup works, [`remember`](https://laravel.com/rust/docs/cache#retrieve-and-store) saves the release for that repository. If GitHub returns an error, the handler logs it and shows `Release unavailable` for that row. Laravel will still use cached releases for the other repositories.

_To add a fourth repository, you still need to edit `REPOS` and rebuild the app. In Part 2, we’ll add a form for `owner/repo` and use a Laravel Rust model to save it in SQLite._