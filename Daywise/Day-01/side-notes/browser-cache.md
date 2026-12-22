# Side note: Browser cache — what it is and how it's stored

> Doubt raised during revision (Day 1, 2026-12-22). Full caching coverage comes on Day 6.

## What is a cache?

A **cache** is a copy of data kept somewhere faster or closer than its original source, so you don't
have to fetch or compute it again.

## Does it have a data structure? Yes: a key → value map

Every cache, including the browser's, is basically a **hash map**, plus a rule for what to throw away
when it fills up.

**Key** = which request this is:

```
(top-level site, URL)    e.g.  ("https://example.com", "https://cdn.x.com/app.js")
```

- The **URL** is the main part.
- The **top-level site** has been part of the key since around 2020–21, when browsers started
  **partitioning** the cache. Site A and site B each get their own copy of the same CDN file, so one
  site can't detect what you visited on another.
- Normally only `GET` responses are cached.
- The `Vary` header (e.g. `Vary: Accept-Encoding`) tells the cache to check certain request headers
  too, so a gzip copy and a plain copy aren't mixed up.

**Value** = the stored response:

```
{
  status: 200,
  headers: { Cache-Control: max-age=3600, ETag: "abc123", Content-Type: ... },
  body: <bytes of the file>,
  metadata: { stored_at, last_used, size }
}
```

The headers matter as much as the body:
- `Cache-Control: max-age=N` says how long the copy stays **fresh**. While it's fresh, the browser
  makes no network request at all.
- When it goes **stale**, the browser **revalidates**: it sends `If-None-Match: <ETag>` or
  `If-Modified-Since`. If nothing changed, the server replies **`304 Not Modified`** with no body,
  and the browser reuses its copy.

## Two layers, two physical forms

| Layer | Where it lives | Structure | Lifetime |
|---|---|---|---|
| **Memory cache** | RAM, inside the tab's renderer process | In-memory hash map | Gone when the tab/page closes |
| **Disk cache** | Files in the browser profile folder | Index file + one file per entry | Survives restarts |

Chrome's disk cache (its "simple cache" backend), roughly:

```
...\User Data\Default\Cache\Cache_Data\
   index                ← table: hash(key) → entry info (size, last-used time)
   3f2a9c..._0          ← one file per entry, named by the hash of the key
   8b71e0..._0             inside: key + response headers + body
```

So it's a hash map spread across the file system.

**See it yourself:** DevTools → Network → Size column shows `(memory cache)` or `(disk cache)`.

## Eviction: LRU (Least Recently Used)

A cache has a size limit, so it must decide what to delete. Browsers use LRU-like rules based on
last-used time, and the details vary by browser.

The classic way to build an LRU cache (a common interview question):

```
HashMap: key → node            (find any entry in O(1))
Doubly linked list of nodes:   (keep the order of use)

  [most recent] ⇄ B ⇄ D ⇄ A ⇄ C [least recent]
                                  ↑ evict from this end

get(key):  find via map, move node to front      → O(1)
put(key):  insert at front; if full, remove tail → O(1)
```

Python: `functools.lru_cache`, or build one with `collections.OrderedDict`.

## Don't confuse it with other browser storage

| Storage | Who controls it | Structure |
|---|---|---|
| **HTTP cache** (above) | The browser, automatically, following response headers | URL-keyed map |
| **Cache API** (Service Workers) | Your JavaScript, explicitly | Named caches of Request → Response pairs |
| **localStorage** | Your JavaScript | String key → string value |
| **IndexedDB** | Your JavaScript | Object database with indexes |
| **Cookies** | Server (`Set-Cookie`) or JS | Small name=value pairs, sent with every request |

## Interview one-liner

"The browser HTTP cache is a key-value store. The key is the URL plus a partition key, and the value
is the full response with its headers. It's kept in RAM and on disk, entries are evicted LRU-style,
and `Cache-Control` and `ETag` headers control freshness and revalidation."

## Sources

- MDN: HTTP caching — https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching
- Chromium docs: disk cache / "simple cache" backend design (search "chromium simple cache backend")
