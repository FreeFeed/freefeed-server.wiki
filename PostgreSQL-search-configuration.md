This document describes the PostgreSQL search configuration used on freefeed.net.

Unzip files from the [dictionaries archive](./assets/dictionaries.zip) to the PostgreSQL _tsearch_data_ directory (it may be _/usr/share/postgresql/tsearch_data_ or a similar path). The archive contains the files from [assets/dictionaries](./assets/dictionaries/). Install them on every PostgreSQL server that executes search queries, including replicas.

The directory used by a particular PostgreSQL installation can be found with:

```sh
pg_config --sharedir
```

The _tsearch_data_ directory is located inside the returned directory.

Then execute the following commands:

```sql
CREATE TEXT SEARCH DICTIONARY public.hunspell_en_us (
    TEMPLATE = ispell,
    dictfile = en_us,
    afffile = en_us
);
CREATE TEXT SEARCH DICTIONARY public.hunspell_ru_ru_aot_e (
    TEMPLATE = ispell,
    dictfile = ru_ru_aot_e,
    afffile = ru_ru_aot_e
);

CREATE TEXT SEARCH DICTIONARY public.freefeed_prefix_fixes (
    TEMPLATE = synonym,
    synonyms = freefeed_prefix_fixes
);

ALTER TEXT SEARCH DICTIONARY public.freefeed_prefix_fixes
  OWNER TO freefeed;

CREATE TEXT SEARCH DICTIONARY public.english_stem_frf (
    TEMPLATE = snowball,
    language = english
);

CREATE TEXT SEARCH DICTIONARY public.russian_stem_frf (
    TEMPLATE = snowball,
    language = russian
);

CREATE TEXT SEARCH CONFIGURATION public.freefeed_fts (
    COPY=russian
);

ALTER TEXT SEARCH CONFIGURATION public.freefeed_fts
  OWNER TO freefeed;

ALTER TEXT SEARCH CONFIGURATION public.freefeed_fts
  ALTER MAPPING FOR asciiword, asciihword, hword_asciipart WITH hunspell_en_us, english_stem_frf;

ALTER TEXT SEARCH CONFIGURATION public.freefeed_fts
  ALTER MAPPING FOR word, hword, hword_part WITH freefeed_prefix_fixes, hunspell_ru_ru_aot_e, russian_stem_frf;
```

Configure your freefeed-server instance to use 'public.freefeed_fts' as _postgres.textSearchConfigName_.

## Updating the dictionary files

For a database already configured as described above:

1. Replace the corresponding files in the PostgreSQL _tsearch_data_ directory with all files from the [dictionaries archive](./assets/dictionaries.zip) on every server, including replicas.
2. Reload all file-based dictionaries in every writable database that uses them. Physical replicas receive these catalog changes from the primary and do not need a separate SQL command:

```sql
BEGIN;

ALTER TEXT SEARCH DICTIONARY public.hunspell_en_us (
    dictfile = en_us,
    afffile = en_us
);

ALTER TEXT SEARCH DICTIONARY public.hunspell_ru_ru_aot_e (
    dictfile = ru_ru_aot_e,
    afffile = ru_ru_aot_e
);

ALTER TEXT SEARCH DICTIONARY public.freefeed_prefix_fixes (
    synonyms = freefeed_prefix_fixes
);

COMMIT;
```

Copy the files before reloading the dictionaries. PostgreSQL reads their contents when `ALTER TEXT SEARCH DICTIONARY` runs.

Verify the resulting configuration:

```sql
SELECT token, dictionary, lexemes
FROM ts_debug(
  'public.freefeed_fts',
  'дочь дочери дочерям панда дед архив макрос'
)
WHERE alias = 'word';
```

The forms of _дочь_ should be recognized by _freefeed_prefix_fixes_ and produce `{дочь}`. The other words should be recognized by _hunspell_ru_ru_aot_e_ without unrelated lexemes produced by prefix removal.

## Existing search vectors

Changing the text search configuration affects queries and newly generated vectors immediately. It does not modify `tsvector` values already stored in the database.

FreeFeed stores search vectors in the following columns:

- `posts.body_tsvector`
- `comments.body_tsvector`
- `users.screen_name_tsvector`
- `users.description_tsvector`

These values must be regenerated in batches using FreeFeed's `toTSVector()` implementation. A plain `REINDEX` is not sufficient because the old lexemes are stored in the column values. Replacing them with a direct `to_tsvector()` call is also not equivalent: the server additionally handles links, mentions, hashtags, and exact-word lexemes.

Run the following commands from the _freefeed-server_ repository:

```bash
yarn babel bin/reindex_search.js --restart
yarn babel bin/reindex_accounts.js --restart
```

The second command also regenerates `users.username_tsvector`, although that column does not use this text search configuration.

## Updating the archive

Enable the tracked pre-commit hook once per checkout:

```sh
git config core.hooksPath .githooks
```

When files in _assets/dictionaries_ are staged, the hook rebuilds and stages _assets/dictionaries.zip_. The commit is rejected if that directory also contains unstaged changes.
