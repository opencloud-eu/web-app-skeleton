# web-app-skeleton

This repository provides all the bits and pieces for an easy start to build your own web app for OpenCloud.

See the [developer documentation](https://docs.opencloud.eu/docs/next/dev/web/extension-system/) for setup, development, testing and publishing instructions.

## Keep the entry small

OpenCloud Web loads the entry of every enabled app (`src/index.ts`) before it shows anything. Keep it to registering your app, and load everything else once it is used:

- Load views in your routes via `() => import('./views/MyView.vue')`, like `HelloView` here.
- Import heavy libraries with `await import()` where you use them.
- Put your translations into `l10n/translations.json`. They are imported via `virtual:l10n`, so Web only loads the messages of the current language.

See the README of [`@opencloud-eu/extension-sdk`](https://github.com/opencloud-eu/web/tree/main/packages/extension-sdk) for details.
