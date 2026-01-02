# Do & Don't for Temporal Dynamic Config

# ✅ DO

-   Use dynamic config for development tuning
-   Enable feature flags safely
-   Tune throughput and retries based on workload

# ❌ DON'T

**1. `system.forceSearchAttributesCacheRefreshOnRead`**

    system.forceSearchAttributesCacheRefreshOnRead:
      - value: true
        constraints: {}

#### What it does

This flag forces Temporal to **refresh Search Attribute metadata cache
on every read operation** instead of relying on the cached in-memory
state.

Search Attribute metadata includes things like: 
- attribute names 
- data types 
- validation rules

Normally, Temporal caches this metadata in-memory to avoid hitting DB / ES for every query.
Normally, when you add a new search attribute, the cache updates after: \
✔ a TTL expiry
or \
✔ service restart \
Thus this adds to - \
✔ reduce load\
✔ improve performance\
✔ avoid repeated DB / Elasticsearch lookups

When this flag is set to `true`, Temporal will: 🔄 refresh the metadata
cache *every single time search attributes are queried*

This means: -  
- if you add a new search attribute 
- you can query it
immediately 
- without restarting services 
- or waiting for cache refresh TTL

So it is **very convenient for local development**.

------------------------------------------------------------------------

### 🚨 Why you SHOULD NOT use this in production

Because forcing refreshes on every read:

❌ bypasses caching\
❌ increases database load\
❌ increases latency\
❌ hurts scalability\
❌ makes high‑throughput systems slower

Imagine thousands of queries per second ---\
each one forcing a cache reload 😬\
That becomes expensive very fast.

This flag exists only to make development easier --- not to support
real‑world traffic.

------------------------------------------------------------------------

### 🟢 Recommended Usage

Environment         Setting
------------------- -------------------
Local Development   `true`
Production          `false` (default)

In production, search attribute metadata rarely changes. Caching is the
right approach.

------------------------------------------------------------------------

### 🧠 Simple Rule

If your system handles *any meaningful traffic*:

👉 **Do NOT enable `system.forceSearchAttributesCacheRefreshOnRead` in
production**

Only enable it when: 
✔ experimenting\
✔ testing\
✔ learning Temporal\
✔ iterating on attribute definitions

------------------------------------------------------------------------