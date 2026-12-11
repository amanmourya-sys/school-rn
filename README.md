# School pickup check, React Native version

Makes sure the adult collecting a child is on the approved list. This is the React Native version, written in TypeScript.

Staff capture a face at the gate and the match runs against the approved guardians.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## How to run it

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Gotchas

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

Thanks for reading. Pull requests with small fixes are fine.
