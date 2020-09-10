This document describes the PostgreSQL search configuration used on freefeed.net.

Unzip files from the [dictionaries archive](../assets/dictionaries.zip) to the Postgres' _tsearch_data_ directory (it may have _/usr/share/postgresql/tsearch_data_ or similar path).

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
  ALTER MAPPING FOR word, hword, hword_part WITH hunspell_ru_ru_aot_e, russian_stem_frf;
```

Configure your freefeed-server instance to use 'public.freefeed_fts' as _postgres.textSearchConfigName_.