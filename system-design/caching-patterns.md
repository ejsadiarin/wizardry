---
date: 2026-08-19T16:58
title: Caching Patterns in System Design
tags: 
    - system-design
---
<!-- 2026-08-19-1658 (August 19, 2026 04:58:48 PM) -->

# Caching Patterns in System Design

## 1. Cache-aside

- most commonly used
- Application manages the cache logic

**Read path:**

1. Application checks the cache for the requested data
2. If found (cache hit), return the cached value
3. If not found (cache miss), query the database
4. Store the database result in the cache with a TTL
5. Return the result to the caller

**Write path:**

1. Application writes to the database
2. Application invalidates (deletes) the corresponding cache entry
3. The next read triggers a cache miss and repopulates the cache from the database

---

## 2. Write-through

- Application reads to cache
    - if cache hit, then return data from cache

- If cache miss, Application writes to cache and database synchronously

---
## 3. Write-behind

- Server reads from cache first 
    - if cache hit, then return data from cache
    - if cache miss, then update cache (write) then return data from cache
- Asynchronously update the database based on cache data (*in the background*) **for syncing**

