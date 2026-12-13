# Bitget Wallet Clone (Ubuntu APK pipeline)

Native Android shell + pixel-styled WebView wallet UI.

## Features
- Token dashboard: USDT.z, BabyDoge, BNBTiger, BNB (0 balance / gas gate)
- Send flow with address validation, contacts, MAX
- Bitget-style slide-in notifications (error / success / info)
- 0.023 BNB gas-fee error when BNB balance is 0
- Sends reflect instantly on the dashboard and in History
- State persisted in localStorage

## Build
```
./gradlew assembleRelease
```
Signed with `~/SHADOW-APK-BUILDER/keys/release.jks`.

Demo build — balances are local, nothing is broadcast.
