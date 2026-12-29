# VerifyScript case study

From the root of this checkout, run the VerifyScript CLI.

```sh
vsc check --isolated --safe-integer lib/request.js lib/response.js lib/application.js lib/utils.js
```

The checks cover fifteen decisions extracted from request, response, view engine and utility code. They leave proxy trust, request handling, external MIME lookups and cookie serialization outside the proofs.

Each proof assumes its declared input types and preconditions. The CLI checks these helpers independently of their callers.

## Checked functions

- `lib/application.js#engineExtension`
- `lib/request.js#allowsFreshResponse`
- `lib/request.js#canCheckFreshness`
- `lib/request.js#connectionProtocol`
- `lib/request.js#firstProtocol`
- `lib/request.js#forwardedHost`
- `lib/request.js#hostnameFromHost`
- `lib/request.js#isXHR`
- `lib/response.js#canMeasureDirectly`
- `lib/response.js#cookieLifetime`
- `lib/response.js#isInvalidStatus`
- `lib/response.js#needsMimeLookup`
- `lib/response.js#stripsEntityHeaders`
- `lib/utils.js#parameterEnd`
- `lib/utils.js#withinHopLimit`
