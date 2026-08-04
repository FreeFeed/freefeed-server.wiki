This document describes the PostgreSQL search configuration used on freefeed.net.

Unzip files from the [dictionaries archive](./assets/dictionaries.zip) to the PostgreSQL _tsearch_data_ directory (it may be _/usr/share/postgresql/tsearch_data_ or a similar path). Copy [freefeed_prefix_fixes.syn](./assets/freefeed_prefix_fixes.syn) to the same directory. The files must be installed on every PostgreSQL server that executes search queries, including replicas.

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

## Updating an existing configuration

For a database already configured according to an earlier version of this document:

1. Copy [freefeed_prefix_fixes.syn](./assets/freefeed_prefix_fixes.syn) to the PostgreSQL _tsearch_data_ directory on every server.
2. Create the synonym dictionary and add it as the first dictionary for Russian words:

```sql
BEGIN;

CREATE TEXT SEARCH DICTIONARY public.freefeed_prefix_fixes (
    TEMPLATE = synonym,
    synonyms = freefeed_prefix_fixes
);

ALTER TEXT SEARCH DICTIONARY public.freefeed_prefix_fixes
  OWNER TO freefeed;

ALTER TEXT SEARCH CONFIGURATION public.freefeed_fts
  ALTER MAPPING FOR word, hword, hword_part WITH freefeed_prefix_fixes, hunspell_ru_ru_aot_e, russian_stem_frf;

COMMIT;
```

The order is significant: PostgreSQL stops at the first dictionary that recognizes a token. The synonym dictionary protects selected words from incorrect prefix removal by the Hunspell dictionary.

Verify the resulting configuration:

```sql
SELECT token, dictionary, lexemes
FROM ts_debug(
  'public.freefeed_fts',
  'панда панде дед деда архив архивом макрос макроса недолей недоля'
)
WHERE alias = 'word';
```

The protected words and their forms should be recognized by _freefeed_prefix_fixes_. For example, _панда_ must produce `{панда}`, _архивом_ must produce `{архив}`, and _недолей_ must produce `{недолив}`. The unrelated word _недоля_ must still produce `{недоля}`.

## Existing search vectors

Changing the text search configuration affects queries and newly generated vectors immediately. It does not modify `tsvector` values already stored in the database.

FreeFeed stores search vectors in the following columns:

- `posts.body_tsvector`
- `comments.body_tsvector`
- `users.screen_name_tsvector`
- `users.description_tsvector`

These values must be regenerated in batches using FreeFeed's `toTSVector()` implementation. A plain `REINDEX` is not sufficient because the old lexemes are stored in the column values. Replacing them with a direct `to_tsvector()` call is also not equivalent: the server additionally handles links, mentions, hashtags, and exact-word lexemes.

The `users.username_tsvector` column does not use this text search configuration and does not need to be regenerated.

## Updating the synonym file

After replacing _freefeed_prefix_fixes.syn_ on every PostgreSQL server, reload the dictionary configuration:

```sql
ALTER TEXT SEARCH DICTIONARY public.freefeed_prefix_fixes (
    synonyms = freefeed_prefix_fixes
);
```

Stored search vectors must be regenerated again after changing the synonym rules.
