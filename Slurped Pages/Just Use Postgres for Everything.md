---
link: https://www.amazingcto.com/postgres-for-everything/
byline: Stephan Schmidt
site: Amazing CTO
date: 2025-12-13T00:00
excerpt: Replace Redis, MongoDB, Kafka & more with PostgreSQL. Reduce
  complexity, boost development speed. Complete guide with real examples.
twitter: https://twitter.com/@KingOfCoders
slurped: 2026-11-23T16:13
title: Just Use Postgres for Everything
---

### Growing Into Tech Leadership?

Making smart technology choices is what separates good tech leads from great ones. If you're a:

- **Team Lead** looking to level up
- **Engineering Manager** building leadership skills
- **Director or VP of Engineering** shaping strategy
- **Aspiring CTO** planning your career path

I've coached 100+ CTOs and tech leaders in more than 1200 sessions. Let's talk about your growth.

We have invited complexity through the door. But it will not leave as easily.

One way to get complexity out of the door, is simplifying your stack. Reduce the moving parts, speed up development, lower the risk and deliver more features in your startup is **“Use Postgres for everything”**. Postgres can replace - up to millions of users - many backend technologies, Kafka, RabbitMQ, Mongo and Redis among them. This makes every application easier to develop, scale and operate.

![Just use Postgres](app://obsidian.md/images/JustPostgres@872w.30afbf9b.webp)

Less moving parts means fewer developers for parts that don’t provide value or just replicate existing functionality (frontend) and more developers on parts (like the backend) that does provide value to customers. What if you could increase feature output without higher costs? For developers: What about a lower cognitive load? You really deeply understand all moving parts? No more imposter syndrome?

## What is PostgreSQL?

PostgreSQL (Postgres) is an open-source relational database management system that supports both SQL and NoSQL workloads. Unlike specialized databases, Postgres can serve as a cache, message queue, document store, analytics engine, and more - making it an ideal choice for reducing technology stack complexity.

## Why Choose PostgreSQL Over Multiple Specialized Tools?

Startups typically use Redis for caching, MongoDB for documents, Kafka for messaging, and Elasticsearch for search - creating operational overhead, multiple failure points, and [cognitive load for developers](https://github.com/zakirullin/cognitive-load).

PostgreSQL can replace most of these specialized tools for applications serving up to millions of users, delivering:

- faster feature development
- reduced operational overhead
- single point of expertise instead of multiple technologies
- unified monitoring, backup, and scaling strategies

## Just Use Postgres

**Caching instead of Redis**

Use Postgres with [UNLOGGED tables](https://www.compose.com/articles/faster-performance-with-unlogged-tables-in-postgresql/) and TEXT as a JSON data type. [Use stored procedures](https://www.postgresql.org/docs/current/xproc.html) or do as I do, use [ChatGPT](https://chat.openai.com/chat) to write them for you, to add and enforce an expiry date for the data just like in Redis.

**Message queue instead of Kafka**

Use Postgres as a message queue with [SKIP LOCKED](https://www.2ndquadrant.com/en/blog/what-is-select-skip-locked-for-in-postgresql-9-5/) (if you only need a message queue). Or as a job queue in Go with [River](https://brandur.org/river)

**Data warehouse**

Use Postgres with [Timescale](https://www.timescale.com/) as a data warehouse. Use [DuckDB for S3 integration](https://duckdb.org/docs/stable/guides/network_cloud_storage/s3_import.html).

**Data lake**

Use Postgres together with [DuckDB](https://duckdb.org/docs/stable/core_extensions/postgres.html) as a data lake. There is a product for this called [DuckLake](https://ducklake.select/), with Postgres as the catalog.

**In-memory OLAP**

Use Postgres with [pg_analytics](https://docs.paradedb.com/blog/introducing_analytics) as an in memory OLAP [with Apache Datafusion](https://arrow.apache.org/datafusion/)

**Document database instead of MongoDB**

Use Postgres with [JSONB](https://scalegrid.io/blog/using-jsonb-in-postgresql-how-to-effectively-store-index-json-data-in-postgresql/) to store Json documents in a database, search and index them. If you need a more drop-in like replacement, use [DocumentDB](https://github.com/documentdb/documentdb).

**Cron daemon**

Use Postgres as a cron demon to take actions at certain times, like sending mails, with [pg_cron](https://github.com/citusdata/pg_cron) adding events to a message queue.

**Geospatial queries**

Use Postgres for [Geospatial queries](https://postgis.net/).

**Full-text search instead of Elastic**

Use Postgres for [Fulltext Search](https://supabase.com/blog/postgres-full-text-search-vs-the-rest).

**JSON API generation**

Use Postgres to [generate JSON in the database](app://obsidian.md/sql-vs-graphql-performance-for-server-development/), write no server side code and directly give it to the API.

**Auditing**

Use Postgres with auditing with [pgaudit](https://github.com/pgaudit/pgaudit)

**GraphQL delivery**

Use Postgres with a [GraphQL adapter](https://graphjin.com/) to deliver GraphQL if needed.

**Vector database**

Use Postgres with [pgvector](https://github.com/pgvector/pgvector) for embeddings and AI similarity search instead of specialized vector databases.

**Session store**

Use Postgres for web session management instead of Redis with proper indexing on session IDs and expiration timestamps. Use [hstore](https://www.postgresql.org/docs/current/hstore.html) for a key value store. s **Rate limiting**

Use Postgres for API [rate limiting](https://neon.com/guides/rate-limiting) with atomic updates and time-based windows instead of Redis counters.

**Distributed locks**

Use Postgres [advisory locks](https://www.postgresql.org/docs/current/explicit-locking.html#ADVISORY-LOCKS) for coordination between processes and services.

**Event sourcing**

Use Postgres for event-driven architectures with proper ordering and atomic event storage.

**Testing database**

Use Postgres transactions for ephemeral test databases, rolling back after each test for clean state. Use Postgres [template databases](https://supabase.com/blog/postgresql-templates) for fast and easy database creation for tests.

**Metrics and monitoring**

Use Postgres with [pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html) for application performance metrics.

**Webhooks**

Use Postgres with [HTTP extensions](https://github.com/pramsey/pgsql-http) to send HTTP notifications on data changes.

**File storage metadata**

Use Postgres for file metadata and large object storage instead of separate file management systems.

**Secure cryptography**

Use [pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html) for secure cryptography.

**Scale with Postgres**

Scaling databases often happens with partitioning. Use Postgres [partman](https://github.com/pgpartman/pg_partman) to scale your database.

**Multi-tenancy**

Use Postgres [row-level security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) for SaaS applications with tenant isolation.

**Scheduled jobs**

Use Postgres with [pg_timetable](https://github.com/cybertec-postgresql/pg_timetable) for complex job scheduling beyond simple cron.

_Postgres is becoming like Linux. Linux replaced all the other unix/bsd based operating systems into one system - OpenBSD still exist are great, they bring great ideas but have in the grand scheme of things have neglectable market share to the point many people haven’t heard of them. Linux has a development model with modules and userland code, where everyone can participate - and new inventions in operating systems can be implemented._ **The same way Postgres absorbs good ideas of other databases and implements them in a way that is easy to use in existing code bases. With the marketing power and reach of Postgres.**

There I’ve said it, **just use Postgres for everything**.

## How to Install PostgreSQL Extensions

PostgreSQL’s power comes from its extensive extension ecosystem. Here’s how to install extensions to unlock Postgres’s full potential:

### 1. Connect to the PostgreSQL database

First, connect to your PostgreSQL database using the `psql` command-line tool or any PostgreSQL client:

```
psql -U username -d database_name
```

Replace `username` with your PostgreSQL username and `database_name` with your database name.

### 2. Check for available extensions

List all available extensions to see what’s ready to install:

```
SELECT * FROM pg_available_extensions;
```

### 3. Install the extension

Install an extension using the `CREATE EXTENSION` command:

```
CREATE EXTENSION extension_name;
```

For example, to install the [`pgvector`](https://github.com/pgvector/pgvector) extension for key-value pairs:

```
CREATE EXTENSION vector;
```

### 4. Verify the installation

Confirm the extension installed correctly:

```
SELECT * FROM pg_extension;
```

## FAQ

**Q: But what about single points of failure?** A: You mean like having five different systems that can each break? Right now you have Redis, Kafka, and MongoDB. That’s three points of failure, not one. SLAs drop fast, with three systems at 99.9% each, the SLA is 99.7%. With Postgres, you have one system at 99.9%, and you’re done.

**Q: Won’t Postgres be too slow for caching/messaging?** A: [Instagram uses Postgres](https://instagram-engineering.com/handling-growth-with-postgres-5-tips-from-instagram-d5d7e7ffdfcb). They have more users than you. Your startup with 10,000 users doesn’t need Redis performance. You need developer productivity and operational simplicity. When you actually hit Postgres limits - not when you think you will - then add specialized tools.

**Q: My senior developers will revolt if I remove their favorite tools** A: Good senior developers care about shipping features, not playing with toys. Show them the DevEx improvement: one connection pool, one monitoring dashboard, one backup strategy. If they still complain, they’re not as senior as they think. Real developers want to solve hairy feature challenges, not play with more toys.

**Q: This sounds like technical debt waiting to happen** A: Technical debt is having six different query languages, four different monitoring tools, and three different backup strategies. Postgres for everything is technical credit - you’re investing in simplicity that pays dividends later.

**Q: How do I sell this to investors/board members?** A: “We reduced our operational overhead by 60% and increased feature delivery speed by 50%.” They don’t care about your tech stack. They care about results.

## About the Author

**Stephan Schmidt** is a seasoned CTO and technology leader with over 40 years of experience building and scaling software systems. As a former CTO of multiple startups and scale-ups, he has firsthand experience with the operational complexity that comes from managing multiple database technologies.

Stephan has successfully guided engineering teams through technology simplification initiatives, reducing operational overhead while improving developer productivity. His approach of “Postgres for everything” has been battle-tested across various industries and company sizes, from early-stage startups to companies serving millions of users.

Currently providing [CTO coaching](app://obsidian.md/cto-coaching-from-experienced-cto/) to technology leaders worldwide, Stephan helps CTOs make pragmatic technology decisions that prioritize business outcomes over technical complexity.

**About me:** Hey, I'm Stephan, I help [CTOs with Coaching](app://obsidian.md/cto-coaching-from-experienced-cto/), with 40+ years of software development and 25+ years of engineering management experience. I've coached and mentored 100+ CTOs and founders in more than 1200 sparring and coaching sessions. I've founded 3 startups. 1 nice exit. I help CTOs and engineering leaders grow, scale their teams, gain clarity, lead with confidence and navigate the challenges of fast-growing companies.

Most of the CTOs I coach didn't know CTO coaching was a thing until they were already drowning. It is a thing - here's [what it is](app://obsidian.md/what-is-cto-coaching/).