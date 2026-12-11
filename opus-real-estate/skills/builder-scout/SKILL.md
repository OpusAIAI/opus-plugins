---
name: builder-scout
description: Profile a homebuilder or developer in Florida — communities permitted, pending now, estimated homes, and typical time from permit to homes. Use when the user asks who is building where, or to size up a builder.
---
# Builder scout

1. Get the builder name (and county if given).
2. Call `builder_track_record` with `builder` and `county`. If no builder is named, call it with `county` only and rank builders by pending estimated homes.
3. Show: communities permitted, pending now, estimated homes, median years from permit to first homes, counties active.
4. For the top pending communities, call `new_communities_search` with the builder name and list them.

If the result is the free sample, say so and give the link the tool returns.
