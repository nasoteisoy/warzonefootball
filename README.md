# Warzone Football

3D arcade football under stadium lights (Three.js), with power-ups (freeze rays, force fields, bombs, homing rockets, rocket boosters), playable solo against the CPU or online against a friend.

**Play:** https://nasoteisoy.github.io/warzonefootball/

## Online play
- One player taps **Host a game** and shares the 4-letter code (or the invite link).
- The other enters the code and taps **Join**. Host plays Dash (orange), guest plays the Hawks (navy).
- The host's device runs the game and publishes snapshots to Firebase Realtime Database under `warzonefootball/rooms/{CODE}`; the guest sends joystick input and taps back.

The database rules must allow read/write on `warzonefootball/rooms`, for example:

```json
{
  "rules": {
    "warzonefootball": { "rooms": { "$code": { ".read": true, ".write": true } } }
  }
}
```

A Chummy Games project.
