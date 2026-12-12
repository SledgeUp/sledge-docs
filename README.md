# Sledge documentation

The official user guides and technical reference for [Sledge](https://sledgeup.vercel.app/app), published with Mintlify.

[User Guide](https://sledgeup.mintlify.site/guide/first-prediction) · [Technical Docs](https://sledgeup.mintlify.site/technical/architecture)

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

After the project is claimed in Mintlify, connect this repository and the `main` branch through the Mintlify Git settings. Keep operational credentials and internal runbooks in their authorized environments.
