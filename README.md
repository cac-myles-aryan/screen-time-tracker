# Ball and Chain

Ball and Chain is an iOS focus app written in React Native that lets people virtually 'hand their phone' to a friend. Users start a focus session that blocks specific distracting apps on their phone, with any attempts to tamper with or end the session early resulting in a notification to their friend and accountability contact. 


## Features

- Phone-number authentication through Supabase OTP
- Accountability contact selected from the device contacts
- iOS app, category, and web-domain blocking
- Live countdown and automatic session expiry
- Server-side heartbeat and tamper reporting to accountability contact
- End-early requests verified by a Twilio code to accountability contact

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
  app/                 UI/Screens and Expo Router layouts
  lib/                 Authentication, Supabase, session, and phone helpers
modules/focus-control/  iOS native module and Screen Time extensions
supabase/
  schema.sql           Database tables, RLS, functions, and scheduled jobs
  functions/          Notification and early-session-end Edge Functions
assets/                Icons and images
app.json               Expo app configuration
```


## Test-Flight Info (TODO)


## License

See [LICENSE](LICENSE).
