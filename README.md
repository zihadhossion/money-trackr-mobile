# Money Trackr — Mobile App

The Android and iOS client of Money Trackr, a personal finance app for tracking income, expenses, lending and a monthly budget. Built with Expo and React Native in TypeScript.

**Android build:** [latest EAS build](https://expo.dev/accounts/zihadhossion/projects/money-trackr-mobile/builds/cfb32163-61e1-4690-acf8-04be9be63dc1)

Part of a three-repo project:

- Mobile app: this repository
- API: [money-trackr-backend](https://github.com/zihadhossion/money-trackr-backend) (NestJS, MongoDB)
- Web app: [money-trackr-frontend](https://github.com/zihadhossion/money-trackr-frontend), live at [money-trackr-frontend.vercel.app](https://money-trackr-frontend.vercel.app)

## Features

- **Dashboard** with balance, income and expense totals, budget usage and charts
- **Income and expenses** with filters, pagination and category breakdowns
- **Lending** for money lent or borrowed, with repayment records and due dates
- **Categories** with custom icons and colours, and **notes**
- **Budget alerts** with a warning at 80% and an alert at 100% of the monthly budget
- **Settings** for currency, monthly budget, language and profile photo
- **English and Bangla** interface
- **Google sign-in** with automatic token refresh
- Light, dark and system theme

## Tech stack

| Category | Technology |
|---|---|
| Framework | Expo ~55 + React Native 0.83 |
| Language | TypeScript ~5.9 |
| Routing | Expo Router (file-based) |
| State | React Context (auth, theme, currency, language) |
| Authentication | `@react-native-google-signin/google-signin` + the API's JWTs |
| Storage | Expo SecureStore for tokens, AsyncStorage for preferences |
| HTTP | Axios with request and refresh interceptors |
| Charts | react-native-gifted-charts |
| i18n | i18next + react-i18next |
| Build | EAS Build, with an EAS workflow that builds Android on every push to `main` |

## How it works

### Tokens in SecureStore, sent as a Bearer header

React Native has no cookie jar, so the app does not use the API's cookies. After Google sign-in it takes the access and refresh tokens from the response body and keeps them in Expo SecureStore (the Android Keystore or the iOS Keychain), not in plain AsyncStorage. A request interceptor attaches `Authorization: Bearer …` and the user's `Accept-Language` to every call. The API accepts the same tokens from a cookie or a header, so web and mobile share one auth contract.

### Refresh and replay on 401

The response interceptor in `src/services/api.ts` catches a `401`, sends the stored refresh token to `POST /auth/refresh`, saves the rotated pair, and replays the failed request. A `_retry` flag makes sure each request refreshes at most once.

### No redirect loop when a session dies

The interceptor lives outside React, so on its own it could clear storage but not the signed-in user held in `AuthContext`. The context would still report the user as signed in, and the login screen would bounce straight back into the tabs forever. `AuthContext` registers a callback with the API client (`setOnAuthFailure`), so a failed refresh clears storage, clears the user, and then routes to login.

On launch, the app restores the session from SecureStore only if the refresh token has not expired. Otherwise it starts at the login screen.

### Fresh data when you come back to a tab

`useRefreshOnFocus` reloads a screen's data whenever the tab regains focus, skipping the first focus so it does not duplicate the initial fetch. An expense added on one tab shows up on the dashboard without a manual pull-to-refresh.

### Budget percentage from the server

The API returns `budgetUsed` already as a percentage of the monthly budget, and the app uses it as is. An earlier version divided it by the budget again, which turned 62% into 0.31% and stopped the 80% and 100% alerts from ever firing.

## Project structure

```
app/
  _layout.tsx         root layout with providers
  (auth)/login.tsx    Google sign-in
  (tabs)/             dashboard, income, expenses, lending, settings
  categories.tsx      category management
  notes.tsx           notes
  guide.tsx           in-app guide
src/
  services/           Axios client and one service per API area
  contexts/           Auth, Theme, Currency, Language
  hooks/              async data, list filters, pagination, bottom sheets, refresh on focus
  components/         ui/, forms/, charts/, skeletons/
  locales/            English and Bangla strings
  utils/              SecureStore helpers, JWT expiry check, currency and dates
.eas/workflows/       EAS workflow that builds Android on push to main
```

## Running locally

Requirements: Node.js 18+, a running [backend](https://github.com/zihadhossion/money-trackr-backend), and Android Studio or Xcode. Google sign-in uses a native module, so the app runs as a development build, not in Expo Go.

```bash
git clone https://github.com/zihadhossion/money-trackr-mobile.git
cd money-trackr-mobile
npm install
cp .env.example .env
```

| Variable | Description |
|---|---|
| `EXPO_PUBLIC_API_URL` | API base URL, for example `http://10.0.2.2:3000/api` from the Android emulator |
| `EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID` | Google OAuth web client id |
| `EXPO_PUBLIC_GOOGLE_ANDROID_CLIENT_ID` | Google OAuth Android client id |
| `EXPO_PUBLIC_GOOGLE_IOS_CLIENT_ID` | Google OAuth iOS client id |

```bash
npm run android   # build and run on an Android emulator or device
npm run ios       # build and run on the iOS simulator
npm start         # start the dev server for an installed development build
```

## Building

```bash
npx eas-cli build --platform android
npx eas-cli build --platform ios
```

## License

Private — all rights reserved.
