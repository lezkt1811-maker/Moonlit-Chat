# ☾ Moonlit Chat

**Real-time celestial chat, badged by your true astronomical 13-sign Moon.**

Moonlit Chat is a single-file web app (`index.html`) for GitHub Pages. Before you enter the chat, the **Moon Gate** works out which of the 13 constellations on the ecliptic held the Moon when you were born, Ophiuchus included. It uses the official IAU constellation boundaries. You then chat with a glowing badge such as `⛎ Ophiuchus Moon` or `♏ Scorpio Moon`.

- No build step and no paid APIs: one HTML file.
- The Moon math runs in the browser with [astronomy-engine](https://github.com/cosinekitty/astronomy) (jsDelivr CDN).
- Live chat uses the Firebase Realtime Database free Spark plan. Until you configure it, the app runs in **demo mode**, where tabs of the same browser chat with each other.

## Features

- **Moon Gate**: enter a display name, birth date, birth time and birth city. You can also skip the maths and pick a Moon sign you already know.
  - The city lookup uses the free, no-key [Open-Meteo geocoding API](https://open-meteo.com/en/docs/geocoding-api), which also gives the time zone (with historical daylight saving). You can set a manual UTC offset instead.
  - **"I don't know my exact birth time"** uses 12:00 noon local time. It also scans the whole day: if the Moon crossed a constellation boundary that day, it says so and gives the local time of the crossing.
  - **Instant reveal**: the glyph, the degree within the constellation (e.g. `14°12′ Ophiuchus`), the constellation's width on the ecliptic, and where the Moon is right now.
- **Live transit banner**: where the Moon actually is now. It updates every minute.
- **Rooms**: the *Global Moonlit Lounge* plus a room for your own Moon sign.
- **13-sign highlight**: tap any of the 13 glyphs to highlight messages from people who share that Moon.
- **Who's online**: a live count for each of the 13 signs, plus a list of names. It sits in a sidebar on desktop and a drawer on mobile.
- **High-contrast celestial UI**: midnight `#0b0714`, plum `#160e29`, gold `#f5c84c`, 18px base text, and a thumb-friendly input bar.

## How the Moon sign is calculated

1. Your local birth time is converted to UTC using the city's IANA time zone, or the UTC offset you chose.
2. `Astronomy.EclipticGeoMoon()` gives the Moon's geocentric ecliptic longitude (true ecliptic and equinox of date).
3. That point on the ecliptic is rotated into J2000 equatorial coordinates. `Astronomy.Constellation()` then looks it up against the IAU constellation boundaries. Precession is handled for any date, so the boundaries drift about 1.4° per century, as they do in the real sky.
4. The degree is measured from the constellation's entry boundary, which is found by bisection along the ecliptic.

This uses the real sky, not the 12 tropical signs. The ecliptic crosses 13 constellations of unequal width. For example, Scorpius covers only about 7° of it, Ophiuchus about 19° and Virgo about 44°.

## Setup

### 1. Publish on GitHub Pages
Repository → **Settings → Pages** → Source: *Deploy from a branch* → `main` / root. The app works right away in demo mode.

### 2. Go live with Firebase (free)
1. Create a project at <https://console.firebase.google.com> (the Spark plan needs no credit card).
2. **Build → Realtime Database → Create database**.
3. **Build → Authentication → Sign-in method → Anonymous → Enable**. The app signs each visitor in anonymously, so the rules below can tie messages to a user.
4. **Project settings → Your apps → Web app (`</>`)**. Copy the config into `FIREBASE_CONFIG` at the top of the script in `index.html`. You need `apiKey`, `authDomain`, `databaseURL`, `projectId` and `appId`. A Firebase web config is not a secret; the database rules are what protect your data.
5. **Authentication → Settings → Authorized domains**: add `<your-user>.github.io`.
6. Paste these **database rules** (Realtime Database → Rules):

```json
{
  "rules": {
    "rooms": {
      "$room": {
        "messages": {
          ".read": "auth != null && $room.matches(/^(lounge|aries|taurus|gemini|cancer|leo|virgo|libra|scorpio|ophiuchus|sagittarius|capricorn|aquarius|pisces)$/)",
          ".indexOn": ["ts"],
          "$msg": {
            ".write": "auth != null && !data.exists() && $room.matches(/^(lounge|aries|taurus|gemini|cancer|leo|virgo|libra|scorpio|ophiuchus|sagittarius|capricorn|aquarius|pisces)$/)",
            ".validate": "newData.hasChildren(['uid', 'name', 'sign', 'text', 'ts']) && newData.child('uid').val() === auth.uid && newData.child('ts').val() === now",
            "uid": { ".validate": "newData.isString()" },
            "name": { ".validate": "newData.isString() && newData.val().length >= 1 && newData.val().length <= 24" },
            "sign": { ".validate": "newData.isString() && newData.val().matches(/^(aries|taurus|gemini|cancer|leo|virgo|libra|scorpio|ophiuchus|sagittarius|capricorn|aquarius|pisces)$/)" },
            "deg": { ".validate": "newData.isNumber() && newData.val() >= 0 && newData.val() < 60" },
            "text": { ".validate": "newData.isString() && newData.val().length >= 1 && newData.val().length <= 500" },
            "ts": { ".validate": "newData.isNumber()" },
            "$other": { ".validate": false }
          }
        }
      }
    },
    "presence": {
      "$room": {
        ".read": "auth != null",
        "$uid": {
          ".write": "auth != null && auth.uid === $uid",
          ".validate": "!newData.exists() || (newData.hasChildren(['name', 'sign', 'ts']) && newData.child('name').isString() && newData.child('name').val().length <= 24 && newData.child('sign').isString())"
        }
      }
    }
  }
}
```

Messages can't be edited or deleted by clients, and each one must carry the sender's own anonymous uid and a server timestamp. The app only loads the last 24 hours (up to 150 messages per room). To keep the database small, you can clear `rooms/` from the Firebase console now and then.

### Settings in `index.html`
| Constant | Default | Meaning |
|---|---|---|
| `FIREBASE_CONFIG` | empty → demo mode | Your Firebase web config |
| `MESSAGE_WINDOW_HOURS` | `24` | How far back messages are loaded |
| `MESSAGE_LIMIT` | `150` | Maximum messages loaded per room |

## Files
```
moonlit-chat/
├── index.html   # the whole app: UI, Moon math, Firebase and demo chat clients
└── README.md
```

## Privacy
Your birth details stay in your browser. Only your display name, Moon sign key and degree are saved: in your browser's localStorage, and in Firebase alongside your messages. The only time a birth detail leaves the device is the city name you type, which is sent to Open-Meteo for the time-zone lookup.
