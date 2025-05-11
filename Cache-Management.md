### Purge All Cache
```bash
$ utility-client -purgeAllCache
```
Removes all cached data for the active client.

### Purge Specific URL Cache
```bash
$ utility-client -purgeURLCache <URI | ./path/to/URLlist>
```
Purges cache for a specific URL or batch list.

### Update Cache TTL
```bash
$ utility-client -updateTTL=<TTL>
```
Sets TTL (time-to-live) for cached content. Value is in days.

### Warmup Cache
```bash
$ utility-client -warmupCache [./path/to/URLlist]
```
Prefetches resources to warm up the cache.