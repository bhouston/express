# VerifyScript case study

This branch checks Express with the VerifyScript CLI. From the root of this checkout, run

```sh
vsc check --isolated --safe-integer lib/request.js lib/response.js
```

The study covers `firstProtocol`, `hostnameFromHost`, `canCheckFreshness`, `allowsFreshResponse`, `isInvalidStatus`. Read each contract for its input assumptions. Checks apply to these helpers in isolation. They do not establish that every caller satisfies those assumptions.

The study extracts pure decisions from request and response handling into named helpers.
