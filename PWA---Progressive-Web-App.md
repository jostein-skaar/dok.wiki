# [Workbox](https://developers.google.com/web/tools/workbox)
Et sett med verktøy som hjelper å lage PWA-er.

## Service Worker
Man kan installere alle NPM-pakkene som trengs og bygge. Men hvis man vil slippe dette, kan man bruke [workbox-sw](https://developers.google.com/web/tools/workbox/modules/workbox-sw). 

I stedet for:
```
import { precacheAndRoute } from 'workbox-precaching';
import {registerRoute} from 'workbox-routing';
import {StaleWhileRevalidate, CacheFirst, NetworkFirst} from 'workbox-strategies';
import {CacheableResponsePlugin} from 'workbox-cacheable-response';
import { ExpirationPlugin } from 'workbox-expiration';
```
må vi da bruke:
```
const {precacheAndRoute} = workbox.precaching;
const {registerRoute} = workbox.routing;
const {CacheFirst, StaleWhileRevalidate} = workbox.strategies;
const {CacheableResponsePlugin} = workbox.cacheableResponse;
const {ExpirationPlugin} = workbox.expiration;
```

Forslag til mappestruktur:
- app/service-worker: Her er service worker-koden
  - workbox-config
  - workbox-service-worker.js


## Kode for å installere
Denne må lages.