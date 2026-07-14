# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository structure

This repo is a **project scaffolding tool**, not an app itself:

- Root (`package.json`, `script.js`, `template.config.js`) is the generator. `template.config.js` defines `placeholderName: "ProjectName"` and `templateDir: "./template"` — running the generator copies `template/` into a new project directory and replaces occurrences of `ProjectName` with the new app's name, then runs `script.js` as a post-init hook (currently just logs completion).
- `template/` is the actual **React Native boilerplate** that gets stamped out for each new app. It is its own nested git repository (has its own `.git`), separate from the root. Almost all real engineering work happens inside `template/`.

When asked to add features, fix bugs, or change app behavior, work inside `template/`, not the root scaffolding files, unless the task is explicitly about the generator itself.

## Commands (run from `template/`)

- `yarn ios` / `yarn android` — run the app in debug mode
- `yarn start` — start Metro bundler (`--reset-cache`)
- `yarn pod` — install iOS CocoaPods (`npx pod-install`)
- `yarn ip` — install deps + pod install + run iOS in one step
- `yarn test` — run Jest tests (single test: `yarn test <path-or-name>` / `yarn test -t "<test name>"`)
- `yarn lint` — `prettier --write .` then `eslint .` (auto-formats, then lints)
- `yarn optimise` — runs `optimise.sh`, a shell script that scans `src/` to find unused components, screens, SVGs, and packages
- `yarn clean:android` / `yarn clean:ios` — clean native build caches
- `yarn build:android` — assemble release APK
- `yarn android:release` — run release build on connected device
- `yarn c:ios` / `yarn c:android` — push a CodePush update (staging)
- `yarn f:ios` / `yarn f:android` — Fastlane build to Firebase App Distribution

### Code generators (`generate.sh`, invoked via `yarn generate`)

- `yarn generate screen <ScreenName>` — creates `src/Screens/<Name>/index.js` and registers export + `PageName`
- `yarn generate component <CompName>` — creates `src/Components/<Name>.tsx` and registers export
- `yarn generate store <StoreName>` — creates a MobX store and registers it in `src/Stores/index.js` at the `//[generate_here]` marker
- `yarn generate util <UtilName>` — creates `src/Utils/<Name>.js`
- `yarn generate language <lang_code>` — creates `src/Translations/Resources/<lang_code>.js`

Generated files follow fixed templates embedded in `generate.sh` — prefer these generators over hand-writing new screens/components/stores/utils so structure and exports stay consistent.

## Architecture (inside `template/src/`)

- **Path alias**: `@/` maps to `src/` (configured via `babel-plugin-module-resolver` in `babel.config.js`). Always import via `@/Components`, `@/Theme`, `@/Stores`, etc., not relative paths across top-level folders.
- **Entry point**: `App.js` — wraps the app in `GestureHandlerRootView` → `SafeAreaProvider` → `PortalProvider`, rehydrates MobX stores from MMKV on mount, shows `Splash` until ready, and renders global overlays (`NoInternetModal`, `InAppUpdateScreen` from CodePush update check, `AppDiaLog` driven by `diaLogStore`) alongside `Navigators/Application`.
- **State (MobX)**: stores live in `src/Stores/*.js` and are instantiated once as singletons exported from `src/Stores/index.js`. Stores needing persistence are added to the `persistStores` array there and persist via `mobx-persist-store` + `react-native-mmkv`. Components subscribe via the `<Obx>{() => ...}</Obx>` render-prop wrapper (mobx-react-lite observer) rather than `observer()` HOCs directly in screen code. Local component state that needs computed values uses `useLocalObserver`/`useLocalObservable` instead of `useState`.
- **Navigation**: `src/Navigators/Application.js` is the root stack; `BottomTab.js` is an example tab navigator. Screens/stacks can be nested arbitrarily — navigate into a nested stack/tab with `navigate("StackName", { screen: "ScreenName" })`. `NavigationUtils.js` exposes navigation actions usable outside of React components via a ref.
- **Theming**: `useAppTheme()` hook (`src/Hooks/useAppTheme.ts`) merges `Colors`/`Images`/`NavigationTheme` based on `appStore.isDarkTheme`, reactively updating via MobX `autorun`. Colors are defined in `src/Theme/Colors.js` (`Colors` + `DarkColors`); don't hardcode colors in components — pull from `useAppTheme().Colors`. Styles use `XStyleSheet` (typed `StyleSheet.create` wrapper) from `src/Theme`.
- **API layer**: `src/Services/Axios.js` holds a single configured axios instance with request/response interceptors (auth headers via `generateHeader()`, unified error shape). `src/Services/Endpoint.js` centralizes endpoint URL strings. `src/Services/Api/` holds per-domain request functions built on `request()`/`RequestMethod`. Base URLs/environment come from `src/Config/index.js`, switched via `APP_ENV` (`EnvType.STG|DEV|PROD|GIT`).
- **Config**: `src/Config/index.js` merges `CommonConfig` with one of `StgConfig`/`DevConfig`/`ProdConfig` based on `APP_ENV`. `src/Config/PageName.js` is the registry of screen name constants used by navigators and generated screens.
- **i18n**: `src/Translations/i18n.js` configures `i18next`/`react-i18next`; resource files live in `src/Translations/Resources/<lang>.js`. Use the `useTranslation()` hook's `t()`; switch language via `i18n.changeLanguage(code)`.
- **Assets**: fonts go in `src/Assets/Fonts` (defined in `src/Theme/Fonts.js`), images in `src/Assets/Images/index.js` (accessed via `useAppTheme().Images`, supports light/dark variants), SVGs are converted to React components (via react-svgr) and used as `<XSvg size={} color={} />`.
- **CodePush / Fastlane**: CodePush app IDs live in `template/package.json` under `codepush`; deployment key in `.env`. Fastlane config is in `ios/fastlane/Fastfile` and `android/fastlane/Fastfile`.

## Conventions

- No semicolons, single quotes, trailing commas (enforced by Prettier config in `template/.prettierrc.js`).
- ESLint extends `@react-native-community`; `react-hooks/exhaustive-deps` is off.
- Components wrap screens in `Container` (handles safe area + status bar) — every screen should be wrapped by `Container`.
- `index.ts`/`index.js` barrel files re-export from `Components`, `Screens`, `Stores`, `Utils`, `Hooks` — new generated files must be added to the relevant barrel (the generators do this automatically).
