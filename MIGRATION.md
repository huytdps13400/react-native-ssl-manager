# Migration guide

## v1.x → v2.0 (Nitro Modules)

v2 rebuilds `react-native-ssl-manager` as a [Nitro Module](https://nitro.margelo.com).
The **public JavaScript API is unchanged in name and behavior** — most apps only
need to update dependencies and rebuild.

### 1. Requirements

- **React Native 0.75+** with the **New Architecture** enabled.
- Build tooling: Xcode 16.4+, Android `compileSdk` 34+, NDK 27+.

### 2. Install the new peer dependency

```bash
npm install react-native-ssl-manager react-native-nitro-modules
# or
yarn add react-native-ssl-manager react-native-nitro-modules
```

Then rebuild the native projects:

```bash
cd ios && pod install   # iOS
# Android: a normal Gradle sync / rebuild
# Expo: npx expo prebuild --clean
```

### 3. API changes

The exported functions are the same:

```ts
import {
  setUseSSLPinning,
  getUseSSLPinning,
  setSSLConfig,
  getPinnedDomains,
  isSSLManagerAvailable,
} from 'react-native-ssl-manager';
```

Two behavioral changes to be aware of:

- **`setSSLConfig` takes an object.** Passing a `SslPinningConfig` object is
  preferred. A pre-serialized JSON string still works (it is parsed before
  crossing the native boundary), so existing string callers keep working.
- **No more silent no-op fallback.** If the native module is not linked (e.g.
  the app was not rebuilt), the functions now **throw** a clear error instead of
  resolving as no-ops, and `isSSLManagerAvailable()` returns `false`. Guard with
  `isSSLManagerAvailable()` if you need to handle that case. (A silent no-op
  could be mistaken for active pinning.)

### 4. Certificate rotation / expiration

The Android Network Security Config no longer sets a `pin-set expiration`. In v1
pins defaulted to expiring one year after build, after which Android **silently
stopped enforcing** them (a fail-open). In v2 **pins never expire and are always
enforced**, so make sure your pin-rotation process updates the app's pins
(ship a backup pin per domain) before certificates change.

### 5. Removed options

These v1.1.x options were removed (they enabled fail-open behavior that weakened
the pinning guarantee):

- the `expiration` and `enforcePinning` fields in `ssl_config.json`
- the `pinExpiration` Expo plugin option, the `sslPinExpiration` Gradle
  property, and the `SSL_PIN_EXPIRATION` environment variable

## From react-native-ssl-public-key-pinning

The pins themselves stay the same: both libraries pin the SHA-256 hash of the
certificate's public key. What changes is where they live. Instead of being set
from JavaScript at startup, they are read from `ssl_config.json` when the app
launches, so requests made before your JavaScript runs are pinned too.

You need React Native 0.75+ with the New Architecture. See the
[requirements](README.md#requirements).

### 1. Swap the packages

```bash
npm uninstall react-native-ssl-public-key-pinning
npm install react-native-ssl-manager react-native-nitro-modules
```

Do not keep both. Each of them takes over the app's networking, and both use
TrustKit on iOS.

### 2. Move the pins to `ssl_config.json`

Before:

```js
await initializeSslPinning({
  'example.com': {
    includeSubdomains: true,
    publicKeyHashes: ['CLOmM1/OXvSPjw5UOYbAf9GKOxImEp9hhku9W90fHMk='],
    expirationDate: '2027-12-31',
  },
  'api.example.org': {
    publicKeyHashes: ['hxqRlPTu1bMS/0DITB1SSu0vd4u/8l8TjPgfaAp63Gc='],
  },
});
```

After:

```json
{
  "sha256Keys": {
    "example.com": ["sha256/CLOmM1/OXvSPjw5UOYbAf9GKOxImEp9hhku9W90fHMk="],
    "api.example.org": ["sha256/hxqRlPTu1bMS/0DITB1SSu0vd4u/8l8TjPgfaAp63Gc="]
  },
  "domains": {
    "example.com": { "expirationDate": "2027-12-31" },
    "api.example.org": { "includeSubdomains": false }
  }
}
```

The example is shortened: keep at least two pins per domain.

- **Add `sha256/`** in front of every hash.
- **`includeSubdomains` is on by default here, and off there.** Set it to
  `false` for every domain that did not have it, or its subdomains are pinned
  too and stop working if they use another certificate.
- `expirationDate` works the same way.

Expo apps also add `react-native-ssl-manager` to `plugins`, see
[installation](README.md#expo). Then rebuild the app.

### 3. Replace the API calls

| Before | After |
|--------|-------|
| `initializeSslPinning(options)` | Remove it. For pins you only know at runtime, use `setSSLConfig(config)` |
| `disableSslPinning()` | `setUseSSLPinning(false)`. It is remembered, so turn it back on with `true` |
| `isSslPinningAvailable()` | `isSSLManagerAvailable()` |
| `addSslPinningErrorListener(fn)` | `addPinningFailureListener(fn)` |
| `error.serverHostname` | `event.host` |
| `subscription.remove()` | Call the function that the listener returned |

On iOS, `setSSLConfig` and `setUseSSLPinning` take effect at the **next
launch**. On Android they apply to the requests that follow.

If you changed pins with an over-the-air JavaScript update, that no longer
reaches `ssl_config.json`, which is part of the native build. Use
[signed pin bundles](README.md#advanced) instead.

### 4. Check it

```bash
npx react-native-ssl-manager verify
```

It connects to every domain and fails when none of your pins match.
