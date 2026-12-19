# Sledge documentation

The official user guides and technical reference for [Sledge](https://sledge.live/app), published with Mintlify.

[App tour](https://sledgeup.mintlify.site/guide/app-tour) · [User Guide](https://sledgeup.mintlify.site/guide/first-prediction) · [Technical Docs](https://sledgeup.mintlify.site/technical/architecture)

- `guide/` covers the hosted app by user task.
- `technical/` covers API, architecture, program rules, validation, and operations.
- `assets/public-api.json` describes selected public reads. The [backend contract package](https://github.com/SledgeUp/sledge-backend/tree/main/packages/consumer-contracts/src) owns product request and response types.

## Contribute

Use the navigation groups in `docs.json`. Check feature availability against the deployed or explicitly marked prototype build. Update guides when UI labels change and verify examples on the network they name. Screenshots should omit private conversations, keys and personal data.

```sh
npx mint dev
npx mint validate
npx mint broken-links
```

Mintlify publishes from this repository’s `main` branch. Keep operational credentials and internal runbooks in their authorized environments.
