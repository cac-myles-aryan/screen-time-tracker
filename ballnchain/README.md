# Ball and Chain

Ball and Chain is a React Native focus app that lets a person lock themselves into a timed session and choose an accountability contact. On iOS, the app can block selected apps and websites through Apple's Screen Time APIs.

## Features

- Phone-number authentication through Supabase OTP
- 30, 60, 90, or custom focus durations from 15 minutes to 24 hours
- Optional focus note
- Accountability contact selected from the device contacts
- iOS app, category, and web-domain blocking
- Live countdown and automatic session expiry
- Server-side heartbeat and tamper reporting
- Accountability contact notification for revoked authorization or a dropped shield
- Early-end requests verified by a Twilio code

## Stack

- Expo and React Native
- Expo Router
- Supabase Auth, Postgres, Edge Functions, and RLS
- Twilio SMS and Twilio Verify
- iOS FamilyControls, ManagedSettings, and DeviceActivity
- TypeScript and JavaScript

## Project structure

```text
src/
  app/                 Screens and Expo Router layouts
  lib/                 Authentication, Supabase, session, and phone helpers
modules/focus-control/  iOS native module and Screen Time extensions
supabase/
  schema.sql           Database tables, RLS, functions, and scheduled jobs
  functions/          Notification and early-session-end Edge Functions
assets/                Icons and images
app.json               Expo app configuration
```

## Requirements

- Node.js and npm
- A Supabase project
- A Twilio account for SMS and verification
- An Apple Developer account and a physical iOS device for native Screen Time features
- Xcode for building the iOS development or release application

Screen Time blocking is iOS-only and cannot be meaningfully tested in Expo Go or the iOS Simulator.

## 1. Install dependencies

Run these commands from the `ballnchain` directory:

```bash
npm install
```

## 2. Configure the app

Create `.env.local` in the `ballnchain` directory:

```env
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
```

Restart the Expo development server after changing environment variables.

## 3. Set up Supabase

1. Create a Supabase project.
2. Enable the Phone provider under **Authentication > Providers**.
3. Configure your phone OTP provider according to your Supabase project settings.
4. Open the Supabase SQL editor and run `supabase/schema.sql`.
5. Install the Supabase CLI if needed:

```bash
npm install --global supabase
```

Set the secrets used by the Edge Functions:

```bash
supabase secrets set \
  TWILIO_ACCOUNT_SID=ACxxxxxxxx \
  TWILIO_AUTH_TOKEN=your_auth_token \
  TWILIO_FROM=+15551234567 \
  TWILIO_VERIFY_SERVICE_SID=VAxxxxxxxx
```

Deploy the functions:

```bash
supabase functions deploy notify-contact
supabase functions deploy request-end
supabase functions deploy confirm-end
supabase functions deploy sweep-stale-sessions
```

The `respond-end` function is an alternative unsigned link-response implementation and is not the current early-end flow, which uses the Twilio Verify code sent by `request-end`.

## 4. Configure iOS Screen Time

The repository includes the native Family Controls module under `modules/focus-control`.

1. Open `app.json` and confirm the bundle identifier and app group:

```json
"bundleIdentifier": "com.anonymous.ballnchain"
"group.com.anonymous.ballnchain"
```

2. A paid Apple Developer account is required for development builds using the Family Controls entitlement.
3. Generate the native project:

```bash
npx expo prebuild --platform ios
```

4. Open `ios/` in Xcode, then add two targets:
   - **Device Activity Monitor Extension** using `modules/focus-control/extensions/FocusMonitor/`
   - **Shield Configuration Extension** using `modules/focus-control/extensions/FocusShield/`
5. Enable the `com.apple.developer.family-controls` entitlement for the app and both extension targets.
6. Add `group.com.anonymous.ballnchain` to the App Groups entitlement for the app and both extensions.
7. Run the app on a physical device:

```bash
npx expo run:ios --device
```

Family Controls Distribution approval may be required before App Store or TestFlight distribution.

## 5. Run the app

Start the Expo development server:

```bash
npm start
```

Platform commands:

```bash
npm run android
npm run ios
npm run web
```

Web and Android builds can run the app interface, but the native iOS app-blocking module is unavailable outside a configured iOS development build.

## Available scripts

| Command | Purpose |
| --- | --- |
| `npm start` | Start the Expo development server |
| `npm run android` | Start and open the Android app |
| `npm run ios` | Build and open the iOS app |
| `npm run web` | Start the web app |
| `npm run lint` | Run Expo ESLint |

## How sessions work

1. The user creates a profile and signs in with a phone OTP.
2. The user chooses a duration, optional focus note, and accountability contact.
3. Supabase stores the session and iOS applies the selected app and website shield.
4. The app sends a heartbeat while the session is active.
5. Revoking Screen Time authorization or lifting the shield triggers a notification to the accountability contact.
6. The session expires automatically, or it can end early after the user obtains and enters a Twilio Verify code from the contact.

## Supabase scheduling

`supabase/schema.sql` creates per-session and per-minute expiry jobs using `pg_cron`. It also adds heartbeat and stale-session support. The optional stale-session sweep should use a conservative threshold because iOS may suspend a background app.

## Native module behavior

The native module is documented separately in [`modules/focus-control/README.md`](modules/focus-control/README.md).

Important limitations:

- iOS sessions must be at least 15 minutes.
- Family Controls may expose opaque app tokens rather than app names.
- Revoking permissions or deleting the app can remove on-device protections.
- A heartbeat cannot be sent reliably while the app is terminated or offline.
- Expo Go does not include the custom native module.

## Security notes

- Do not commit Supabase service-role keys or Twilio credentials.
- Public app environment variables must contain only Expo public values and the Supabase publishable key.
- Row Level Security restricts users to their own sessions and profiles.
- Keep service-role credentials in Supabase Edge Function secrets only.

## License

See [LICENSE](LICENSE).
