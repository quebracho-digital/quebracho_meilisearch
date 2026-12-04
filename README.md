# Quebracho Meilisearch

[![Drupal 10.3 · 11](https://img.shields.io/badge/Drupal-10.3%20%C2%B7%2011-0678BE?logo=drupal&logoColor=white)](https://www.drupal.org/)
[![PHP 8.1+](https://img.shields.io/badge/PHP-8.1%2B-777BB4?logo=php&logoColor=white)](https://www.php.net/)
[![Search API backend](https://img.shields.io/badge/Search%20API-backend-0678BE)](https://www.drupal.org/project/search_api)
[![Meilisearch](https://img.shields.io/badge/engine-Meilisearch-FF5CAA?logo=meilisearch&logoColor=white)](https://www.meilisearch.com/)
[![Fork of the meilisearch module](https://img.shields.io/badge/fork%20of-meilisearch-lightgrey)](https://www.drupal.org/project/meilisearch)
[![PHPStan level 5](https://img.shields.io/badge/PHPStan-level%205-4F5B93)](phpstan.neon)
[![CI: tests](https://img.shields.io/github/actions/workflow/status/quebracho-digital/quebracho_meilisearch/test.yml?branch=main&label=tests)](https://github.com/quebracho-digital/quebracho_meilisearch/actions/workflows/test.yml)
[![License: GPL-2.0-or-later](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)](LICENSE.txt)

A [Meilisearch](https://www.meilisearch.com) backend for Drupal's [Search API](https://www.drupal.org/project/search_api), forked from the contrib [`meilisearch`](https://www.drupal.org/project/meilisearch) module and maintained by [Quebracho](https://quebracho.digital). Not an official Meilisearch package.

## TL;DR

- **What:** the contrib backend (self-hosted or Meilisearch Cloud, Views, Facets, highlighting) plus what [Ombú](https://ombu.quebracho.digital) needs: vectors Drupal provides (a `userProvided` embedder), search by a vector the caller brings (`meilisearch_vector`), and "More like this" through Meilisearch's similar documents.
- **Why a fork:** those changes were proposed upstream ([#3633115](https://www.drupal.org/project/meilisearch/issues/3633115), #3633117, #3633118) without an answer yet, so it lives under its own machine name, `quebracho_meilisearch`.
- **Install:** from this repository with Composer (below); do not enable it next to the contrib `meilisearch`: both declare the `meilisearch` backend.
- **Test:** `scripts/test.sh` runs the suite, Search API's conformance tests included, against a real Meilisearch in Docker.
- **History:** the contrib module's history is kept; its authors keep their credit. GPL-2.0-or-later, like the original.

## Requirements

- Drupal 10.3 or 11, PHP 8.1+
- Search API 1.39+
- Meilisearch 1.16+ (self-hosted) or a Meilisearch Cloud project

## Installation

Add the repository and require it:

```bash
composer config repositories.quebracho_meilisearch vcs https://github.com/quebracho-digital/quebracho_meilisearch
composer require 'quebracho/quebracho_meilisearch:dev-main'
drush en quebracho_meilisearch -y
```

Using Meilisearch Cloud? See [`docs/guides/meilisearch-cloud.mdx`](docs/guides/meilisearch-cloud.mdx).

## Try it

[Meili Kitchen](https://github.com/meilisearch/drupal-meilisearch-demo) is a recipe search demo built with the contrib module: clone it and run `docker compose up --build`.

[![Meili Kitchen: a typo-tolerant recipe search with highlights and facets](https://raw.githubusercontent.com/meilisearch/drupal-meilisearch-demo/main/docs/screenshot.png)](https://github.com/meilisearch/drupal-meilisearch-demo)

## Quick start

1. **Configuration → Search and metadata → Search API → Add server**: pick the **Meilisearch** backend, enter the URL with its port (`http://127.0.0.1:7700`, or your Cloud project URL) and an API key.
2. Add an index on that server, pick content and fields, then **Index now**.
3. Build a view on the index with a fulltext filter.

Keep the API key out of configuration exports by setting it in `settings.php`:

```php
$config['search_api.server.SERVER_ID']['backend_config']['api_key'] = getenv('MEILISEARCH_API_KEY');
```

Use a dedicated key with the `search`, `documents.*`, `indexes.*`, `settings.*`, `tasks.get` and `version` actions rather than the master key.

## Features

- Typo-tolerant, prefix-matching full-text search; keyword, hybrid or semantic mode
- Every Search API condition, including language (`setLanguages()`) and datasource filters
- Facets ([Facets](https://www.drupal.org/project/facets)): limits, minimum counts, missing values, OR facets
- Highlighted, cropped and escaped excerpts (*Meilisearch highlighting* processor)
- Location search with [Search API Location](https://www.drupal.org/project/search_api_location)
- Exact result counts, ranking scores, magic-field sorts
- Index prefixes, so sites and environments can share one instance
- `quebracho_meilisearch_analytics` submodule: click analytics on Meilisearch Cloud
- `hook_quebracho_meilisearch_search_params_alter()` and `hook_quebracho_meilisearch_request_headers_alter()`

Synonyms, stop words, ranking rules and embedders are Meilisearch settings: manage them in the Cloud dashboard, the CLI or the API. The module only sends the attribute lists, pagination and faceting limits, and makes `sort` the first ranking rule of the indexes it creates so explicit sorts are strict.

## How searches differ from the Database backend

- No boolean operators in keywords: parsed keys are flattened, the matching strategy decides how many words must match, negated keys become `-word`.
- The last word matches as a prefix and typos are tolerated.
- Conditions and facets on fulltext fields use whole field values.
- Exact conditions on string values over about 250 bytes cannot match.
- Random sorting is not supported; "relevance, then X" with keywords is relevance order.

Details: [`docs/reference/search-behavior.mdx`](docs/reference/search-behavior.mdx).

## Documentation

The `docs/` directory is a [Mintlify](https://mintlify.com) site:

```bash
cd docs && npx mintlify dev
```

## Development

Tests run against a real Meilisearch, including Search API's backend conformance suite:

```bash
scripts/test.sh
```

See [`docs/reference/development.mdx`](docs/reference/development.mdx).

## License

GPL-2.0-or-later
