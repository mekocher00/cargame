# Parking Lot Hop

A color-matching parking-lot puzzle game. Vehicles block one another, so find
the order that clears a path to the dock and matches riders to cars and buses.

Play the live game: https://mekocher00.github.io/cargame/

GitHub Pages publishes `index.html` from the `main` branch.

## Saved progress and shared leaderboard

Enter a first name and the shared passcode `1234`. The current level is saved
per player on the device; completed levels appear on the public Kocher
Leadership Board. The Firebase settings reuse the Moss & Ember project. The
passcode is public and is only a convenience gate, not account security; names
and scores are public, and scores are client-reported.

For cross-player sync, enable **Anonymous** sign-in in Firebase Authentication
and add this branch inside the existing Realtime Database `rules` object. Keep
the other games' rules in place:

```json
"cargameLeaderboard": {
  ".read": true,
  "$uid": {
    ".write": "auth != null && auth.uid === $uid",
    ".validate": "newData.hasChildren(['name', 'bestLevel', 'updated'])",
    "name": {
      ".validate": "newData.isString() && newData.val().length > 0 && newData.val().length <= 24 && newData.val().matches(/^[^<>]+$/)"
    },
    "bestLevel": {
      ".validate": "newData.isNumber() && newData.val() >= 0 && newData.val() <= 500"
    },
    "updated": {
      ".validate": "newData.isNumber()"
    },
    "$other": {
      ".validate": false
    }
  }
}
```

Until that rule is added, progress still saves on the current device, but the
shared board cannot read or publish scores.