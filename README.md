# Rails Yelp MVP

> **Status:** completed Rails models, associations, and CRUD exercise from 2021. It is an educational restaurant-review application, not a maintained review platform.

The application creates, lists, shows, edits, and removes restaurants. Reviews are nested under a restaurant for creation and can be deleted independently; restaurant pages calculate an average rating from their reviews.

## What it demonstrates

- Full restaurant CRUD through server-rendered Rails views.
- A one-to-many `Restaurant` to `Review` relationship with dependent cleanup.
- Nested review creation and standalone deletion routes.
- Required fields, a fixed restaurant-category set, and integer rating validation from 0 through 5.
- HTML views plus Jbuilder JSON responses for restaurant index and detail surfaces.

## Historical local setup

The lockfile targets Ruby 2.7.3 and Rails 6.0.4. This is a preserved historical toolchain with known dependency advisories, not a claim of current Rails support. If inspected, run it only in an isolated local environment; do not expose or deploy this dependency set.

```bash
bundle install
bin/rails db:setup
bin/rails server
```

Then open `http://localhost:3000/restaurants`.

## Relationship model

```text
Restaurant 1 ── * Review
```

The repository intentionally has no hosted demo, package, release stream, or active CI. Any future runtime upgrade, deployment, or screenshot should come from a separately verified modernized application rather than being implied by this archive.
