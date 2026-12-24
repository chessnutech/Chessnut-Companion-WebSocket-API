# Chessnut Companion WebSocket API · Protocol v1

Use Chessnut Next on a Chessnut Companion to receive clock button presses, switch the active side, read physical board positions, control LEDs and move pieces on Chessnut Move. Protocol v1 provides 16 commands and 7 event types over a local WebSocket connection.

## 1. Connection and lifecycle

1. On Chessnut Companion, open **Chessnut Next**. For board positions, LEDs or piece movement, connect a compatible chessboard first. **Clock buttons work without a chessboard.**
2. Open **Home → WebSocket service** and tap **Start sharing**. Keep this page open.
3. On a device on the same local network, connect to the address shown on the Companion, for example `ws://192.168.1.100:8888/`. The loopback address `127.0.0.1` works only on the Companion itself.
4. Read the initial `hello` event to discover the available features. For clock buttons, check `capabilities.clock.buttonEvents` and send `clock.subscribe`. For physical positions, send `board.subscribe`. Both subscriptions are independent.

See section 10 for the standalone tester, section 11 for a minimal client, section 12 for clock buttons and section 13 for Chessnut Move.

**Network requirements.** Only Chessnut Companion hosts this service. Phones and computers can connect as clients. The service accepts JSON text frames over IPv4 at path `/`. The default port is 8888, configurable from 1024 to 65535. The protocol is incompatible with legacy Evo plain-text commands.

**Use a trusted local network.** The service uses unencrypted `ws://` without authentication. Anyone who can reach the port can read state and request control. Do not expose the port to the internet.

**Lifecycle.** Leaving the service page closes the listener and client connections, cancels queued commands and blinking, waits for active writes, and attempts to stop motion started by the session and clear LEDs. The physical board stays connected. Vision control pauses while this page is open and resumes according to its previous settings on exit. Background operation is not guaranteed.

## 2. Message envelope

Send one JSON object per text frame. Use `version: 1`, a string or integer `id`, a string `command` and an optional `params` object. Omitted or null `params` means `{}`. The server ignores extra fields. Use a unique ID for each request on a connection.

For example, request the current physical position.

```json
{
  "version": 1,
  "id": "request-1",
  "command": "board.getFen",
  "params": {}
}
```

With a connected board and an available position, the server returns a snapshot.

```json
{
  "version": 1,
  "id": "request-1",
  "ok": true,
  "data": {
    "fen": "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR",
    "sequence": 1,
    "boardSession": 1,
    "timestamp": "2026-10-10T08:00:00.000Z"
  }
}
```

Without a connected chessboard, the same request fails. You can still query `board.info` and `clock.info`.

```json
{
  "version": 1,
  "id": "request-1",
  "ok": false,
  "error": {
    "code": "board_disconnected",
    "message": "No physical board is connected."
  }
}
```

Events contain `event` and `data` and have no `id`. They may arrive before a response. Match responses to requests by `id` and use `error.code` for error handling. Malformed JSON returns `id: null`.

## 3. Board and control commands

Success examples below show only `data`; actual responses use the envelope above.

### 3.1. `board.info`

Queries protocol, connection, controller and capabilities without acquiring control.

```json
{
  "version": 1,
  "id": "r1",
  "command": "board.info",
  "params": {}
}
```
Example response `data`:
```json
{
  "protocolVersion": 1,
  "boardSession": 1,
  "model": "general",
  "state": "connected",
  "controllerId": null,
  "capabilities": {
    "readFen": true,
    "move": {"supported": false, "setFen": false, "stop": false},
    "led": {
      "supported": true,
      "colorMode": "monochrome",
      "palette": {},
      "blink": true
    },
    "clock": {
      "supported": true,
      "setActiveSide": true,
      "buttonEvents": true
    }
  },
  "coordinates": "a8-h8,...,a1-h1; fixed physical orientation",
  "clock": {
    "supported": true,
    "state": "connected",
    "lastButton": null,
    "clockSession": 2
  }
}
```

`model` is one of `air`, `airPlus`, `pro`, `go`, `evo`, `evo2`, `general`, `pi`, `move`, `unknown`. `state` is `disconnected`, `scanning`, `connecting` or `connected`. `controllerId` is a client ID or null. `capabilities.readFen` describes protocol support, not current hardware availability.

### 3.2. `board.getFen`

Requires a connected board and an available report; otherwise returns board_disconnected or fen_unavailable.

```json
{
  "version": 1,
  "id": "r2",
  "command": "board.getFen",
  "params": {}
}
```
Example response `data`:
```json
{
  "fen": "8/8/8/8/8/8/8/8",
  "sequence": 1,
  "boardSession": 1,
  "timestamp": "2026-10-10T08:00:00.000Z"
}
```

### 3.3. `board.subscribe`

Subscribes to physical positions even without a connected board. After the response, sends board.fen if a snapshot exists. Repeated subscription replays it. Subscription survives physical-board reconnections.

```json
{
  "version": 1,
  "id": "r3",
  "command": "board.subscribe",
  "params": {}
}
```
Example response `data`:
```json
{
  "subscribed": true
}
```

### 3.4. `board.unsubscribe`

Stops board.fen for this client; other broadcast events still arrive.

```json
{
  "version": 1,
  "id": "r4",
  "command": "board.unsubscribe",
  "params": {}
}
```
Example response `data`:
```json
{
  "subscribed": false
}
```

### 3.5. `session.claim`

Explicitly acquires exclusive control, even without a connected board. Idempotent for the owner; other clients receive controller_busy.

```json
{
  "version": 1,
  "id": "r5",
  "command": "session.claim",
  "params": {}
}
```
Example response `data`:
```json
{
  "controllerId": "client-1"
}
```

### 3.6. `session.release`

Owner only; otherwise not_controller. Stops blinking, attempts to stop session-issued Move motion, clears LEDs and releases control; keeps subscriptions. A hardware stop or clear failure can produce an error event while release still succeeds.

```json
{
  "version": 1,
  "id": "r6",
  "command": "session.release",
  "params": {}
}
```
Example response `data`:
```json
{}
```

### 3.7. `led.set`

Requires a connected board with LED support; acquires free control. Cancels existing blinking, then applies a patch. Example result uses a monochrome board.

```json
{
  "version": 1,
  "id": "r8",
  "command": "led.set",
  "params": {
    "squares": [
      {
        "square": "e2"
      },
      {
        "square": "e4"
      }
    ],
    "replace": true
  }
}
```
Example response `data`:
```json
{
  "squares": {
    "e2": 16777215,
    "e4": 16777215
  },
  "blinking": false
}
```

### 3.8. `led.blink`

Replaces the previous blink group. Starts lit and toggles every intervalMs (full cycle is twice the interval); other retained squares stay steady.

```json
{
  "version": 1,
  "id": "r9",
  "command": "led.blink",
  "params": {
    "squares": [
      {
        "square": "e4"
      }
    ],
    "replace": true,
    "intervalMs": 500
  }
}
```
Example response `data`:
```json
{
  "squares": {
    "e4": 16777215
  },
  "blinking": true
}
```

### 3.9. `led.stopBlink`

Requires a connected board with LED support; acquires free control. Stops blinking and restores the requested steady LED state; does not turn lights off.

```json
{
  "version": 1,
  "id": "r10",
  "command": "led.stopBlink",
  "params": {}
}
```
Example response `data`:
```json
{
  "squares": {
    "e4": 16777215
  },
  "blinking": false
}
```

### 3.10. `led.clear`

Requires a connected board with LED support; acquires free control. Stops blinking and clears all lights.

```json
{
  "version": 1,
  "id": "r11",
  "command": "led.clear",
  "params": {}
}
```
Example response `data`:
```json
{
  "squares": {},
  "blinking": false
}
```

## 4. Control and multiple clients

`session.claim` explicitly acquires control. Valid `led.*`, `move.*` and `clock.setActiveSide` commands acquire it implicitly when free. Only one controller is allowed; other clients may query, subscribe and unsubscribe. Control does not require a connected physical board and is not automatically released when that board disconnects.

When the controller disconnects its WebSocket, old writes complete, session-issued Move motion is stopped on a best-effort basis, and LEDs are cleared before ownership is released, so old cleanup cannot clear a new owner's lights. A hardware write failure may leave the requester owning control; release it or disconnect. A request timeout does not cancel execution on the server: do not blindly resend control commands.

## 5. Physical and displayed FEN

Only the eight piece-placement ranks are accepted, for example `rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR`. Full FEN with side-to-move and castling fields is rejected. Allowed characters are `prnbqkPRNBQK` and digits 1–8, with each rank expanding to exactly eight squares. Validation is structural, without king-count or move-legality checks. Empty boards (`8/8/8/8/8/8/8/8`) and intermediate lifted-piece positions are valid for reports and screen display; move.setFen requires a nonempty target.

The service page shows the latest physical position even before sharing starts and after it stops. It shows an empty board when disconnected or waiting for a report. The service preserves the order of physical reports and suppresses consecutive duplicates. Lifting and placing pieces can produce separate reports. Clients can read the same position with `board.getFen` or `board.subscribe`. The protocol does not provide commands to set the on-screen position or query LED state.

- `sequence`: physical-FEN change counter. A cached startup snapshot may be 0; replaying a snapshot does not increment it.
- `boardSession`: board connection epoch within this service instance; increments on server starts and connection-state changes. Reopening the page creates a new instance, so counters and clientId can reset; they are not globally unique.
- `timestamp`: UTC ISO 8601 time generated when sending this FEN data, not the hardware capture time.
- At startup the service can reuse a cached board position. Connection changes clear the position and requested LEDs and stop blinking. After reconnection, `board.getFen` returns `fen_unavailable` until a fresh report arrives.

Coordinates `a1`–`h8` refer to the fixed physical layout of the board FEN, ordered `a8`–`h8`, …, `a1`–`h1`. Rotating the view leaves these coordinates unchanged. Clients displaying Black at the bottom must map their own view.

## 6. LED control: monochrome, palette and RGB

Copy the requests below into the tester's Raw request field. Use a new id for each request and correlate responses by id. Examples in different subsections are independent; sequences that must be run together are explicitly identified.

### 6.1 Query capabilities before choosing colors

Send this first:

```json
{
  "version": 1,
  "id": "led-info",
  "command": "board.info",
  "params": {}
}
```

Inspect `data.state`, `data.controllerId` and **`data.capabilities.led`** in the response. The same capabilities are included in hello:

| colorMode | Meaning | How to specify a lit square's color | Example |
| --- | --- | --- | --- |
| none | No LED control | Do not send led.* commands | Connections without LED support |
| monochrome | Each square is on/off only; its color cannot be selected | Prefer omitting color; rgb:[255,255,255] is also accepted | Single-color boards |
| palette | Multiple colors, restricted to an advertised set | A name from palette, or an exactly matching rgb value | Move |
| rgb | Each square accepts an RGB color | rgb:[R,G,B], with integer components from 0 to 255 | Evo2 |

**Multicolor includes both palette and rgb: multicolor support does not imply arbitrary RGB support.** Use the capabilities of the current connection, not just the board model. `supported` indicates LED control, `blink` indicates blinking, and `palette` maps names to packed decimal RGB integers.

Every led.* command requires a connected board with supported:true. It implicitly acquires free control; if another client owns Move, LED or clock control, it returns controller_busy. Ownership remains after a successful write until session.release or WebSocket disconnection. board.info does not acquire control.

### 6.2 Parameter placement

Requests contain the `params.squares` array. `replace` and `intervalMs` are siblings of squares inside params, not fields of individual square entries.

| Field | Location | Type / default | Purpose |
| --- | --- | --- | --- |
| squares | params | Nonempty array of 1–64 entries | Squares to modify; required by led.set / led.blink |
| square | Each squares entry | Lowercase a1–h8 string | Fixed physical coordinate, white perspective; independent of rotation of the app view |
| on | Each squares entry | Boolean; defaults to true | true lights the square; false turns it off (led.set only) |
| color | Each squares entry | Palette-name string | Must exactly match the palette key, including case, e.g. darkGreen |
| rgb | Each squares entry | Array of three integers from 0 to 255 | Red, green, blue; not a hexadecimal string or a single packed integer |
| replace | params | Boolean; defaults to false | false keeps omitted squares; true clears them |
| intervalMs | params | Integer, default 500, range 100–10000 | led.blink only; time between on/off transitions |

A lit entry may specify color or rgb, never both, or omit both. on:false ignores color fields. Duplicate squares use the last entry's state, although every entry is still validated. There is no wildcard for all squares: list 64 entries to light the entire board. To turn everything off, use led.clear, not squares:[].

### 6.3 Monochrome LEDs

Example capability object (data.capabilities.led only, not a complete response):

```json
{
  "supported": true,
  "colorMode": "monochrome",
  "palette": {},
  "blink": true
}
```
Light e2 and e4 and clear all other squares. e2 omits color; e4 supplies the white value explicitly. These two forms have the same effect:

```json
{
  "version": 1,
  "id": "mono-on",
  "command": "led.set",
  "params": {
    "squares": [
      {
        "square": "e2",
        "on": true
      },
      {
        "square": "e4",
        "rgb": [
          255,
          255,
          255
        ]
      }
    ],
    "replace": true
  }
}
```
Success response:

```json
{
  "version": 1,
  "id": "mono-on",
  "ok": true,
  "data": {
    "squares": {
      "e2": 16777215,
      "e4": 16777215
    },
    "blinking": false
  }
}
```

Here `[255,255,255]` / `16777215` means “turn on the native light”; **it does not guarantee physically white output**. Hardware with a fixed red LED will still light red. Do not send `[255,0,0]` to request that native red: monochrome mode accepts only omitted color or white RGB. Other RGB values return `unsupported_color`. An empty palette also means color:"white" and color:"red" are not accepted.

### 6.4 Multicolor LEDs: a finite palette (for example, Move)

Example capability object (data.capabilities.led only):

```json
{
  "supported": true,
  "colorMode": "palette",
  "palette": {
    "red": 16711680,
    "green": 65280,
    "blue": 255,
    "darkGreen": 25600,
    "brightGreen": 8388352,
    "yellow": 16776960,
    "orange": 16753920
  },
  "blink": true
}
```

Different squares can use different colors within one request. The following lights e2 red and e4 green and clears all other squares:

```json
{
  "version": 1,
  "id": "palette-on",
  "command": "led.set",
  "params": {
    "squares": [
      {
        "square": "e2",
        "color": "red"
      },
      {
        "square": "e4",
        "color": "green"
      }
    ],
    "replace": true
  }
}
```

```json
{
  "version": 1,
  "id": "palette-on",
  "ok": true,
  "data": {
    "squares": {
      "e2": 16711680,
      "e4": 65280
    },
    "blinking": false
  }
}
```
Exactly matching RGB values are also accepted. This request has the same effect:

```json
{
  "version": 1,
  "id": "palette-rgb",
  "command": "led.set",
  "params": {
    "squares": [
      {
        "square": "e2",
        "rgb": [
          255,
          0,
          0
        ]
      },
      {
        "square": "e4",
        "rgb": [
          0,
          255,
          0
        ]
      }
    ],
    "replace": true
  }
}
```

Current Move palette reference; still query runtime capabilities first:

| color name | rgb parameter | Response integer |
| --- | --- | --- |
| `red` | `[255, 0, 0]` | 16711680 |
| `green` | `[0, 255, 0]` | 65280 |
| `blue` | `[0, 0, 255]` | 255 |
| `darkGreen` | `[0, 100, 0]` | 25600 |
| `brightGreen` | `[127, 255, 0]` | 8388352 |
| `yellow` | `[255, 255, 0]` | 16776960 |
| `orange` | `[255, 165, 0]` | 16753920 |

Choose only colors advertised by the device. `[254,0,0]` is not the advertised red `[255,0,0]` and returns unsupported_color; it is never approximated to red. The Move palette above has no white, so `[255,255,255]` is unsupported too. Omitting color/rgb selects the first palette entry (red above), not the square's previous color. Specify the color explicitly when it matters.

### 6.5 Multicolor LEDs: arbitrary RGB (for example, Evo2)

Example capability object (data.capabilities.led only):

```json
{
  "supported": true,
  "colorMode": "rgb",
  "palette": {},
  "blink": true
}
```
Set e2 to RGB [64,128,255] and e4 to RGB [255,128,0], clearing other squares:

```json
{
  "version": 1,
  "id": "rgb-on",
  "command": "led.set",
  "params": {
    "squares": [
      {
        "square": "e2",
        "rgb": [
          64,
          128,
          255
        ]
      },
      {
        "square": "e4",
        "rgb": [
          255,
          128,
          0
        ]
      }
    ],
    "replace": true
  }
}
```

```json
{
  "version": 1,
  "id": "rgb-on",
  "ok": true,
  "data": {
    "squares": {
      "e2": 4227327,
      "e4": 16744448
    },
    "blinking": false
  }
}
```

Omitted color defaults to white `[255,255,255]`; each square can have its own RGB. Even on RGB boards, color names must be advertised in palette. With the empty palette above, use rgb rather than color:"red". RGB specifies color components; there is no separate brightness, gradient or breathing-effect parameter. `[0,0,0]` remains a black entry in the requested-state map and may look off, but is not removed from squares. To explicitly turn a square off and remove it, use on:false.

### 6.6 Preserve, replace and turn off: all three LED types

Assume e2 and e4 are already lit. Run these two requests in order:

**Step 1: patch.** Turn e2 off, light d4, and preserve e4. replace:false is the default and can be omitted.

```json
{
  "version": 1,
  "id": "patch-lights",
  "command": "led.set",
  "params": {
    "squares": [
      {
        "square": "e2",
        "on": false
      },
      {
        "square": "d4",
        "on": true
      }
    ],
    "replace": false
  }
}
```

Only d4 and e4 remain lit. e4 keeps its existing color; d4 uses the default color for this connection.

**Step 2: replace the entire requested state.** Light only a1; the previous d4 and e4 are cleared.

```json
{
  "version": 1,
  "id": "replace-lights",
  "command": "led.set",
  "params": {
    "squares": [
      {
        "square": "a1"
      }
    ],
    "replace": true
  }
}
```

Rule: **on controls that entry; replace controls omitted squares.** A request containing only `{"square":"e2","on":false}` with replace:true clears every square, not just e2. led.set also cancels existing blinking and restores all retained squares to steady light.

Turn all LEDs off with:

```json
{
  "version": 1,
  "id": "all-off",
  "command": "led.clear",
  "params": {}
}
```

```json
{
  "version": 1,
  "id": "all-off",
  "ok": true,
  "data": {
    "squares": {},
    "blinking": false
  }
}
```

led.clear does not release control. Use session.release to clear LEDs and allow another client to take control.

### 6.7 Blink, stop blinking and clear

First check capabilities.led.blink:true. Monochrome, palette and RGB boards share led.blink with the same color rules as led.set.

This request blinks e4 in the default color, retaining other lit squares as steady lights:

```json
{
  "version": 1,
  "id": "blink-native",
  "command": "led.blink",
  "params": {
    "squares": [
      {
        "square": "e4"
      }
    ],
    "replace": false,
    "intervalMs": 500
  }
}
```

This also sets e4's color: omission uses the default rather than retaining its old color. intervalMs:500 means on for 500 ms, off for 500 ms, then repeat—a full cycle is approximately 1000 ms, not 500 ms.

Multicolor example: blink e2 red and e4 blue together, clearing other squares. This works with palettes advertising those exact colors and with arbitrary RGB mode; **not with monochrome**:

```json
{
  "version": 1,
  "id": "blink-colors",
  "command": "led.blink",
  "params": {
    "squares": [
      {
        "square": "e2",
        "rgb": [
          255,
          0,
          0
        ]
      },
      {
        "square": "e4",
        "rgb": [
          0,
          0,
          255
        ]
      }
    ],
    "replace": true,
    "intervalMs": 500
  }
}
```

```json
{
  "version": 1,
  "id": "blink-colors",
  "ok": true,
  "data": {
    "squares": {
      "e2": 16711680,
      "e4": 255
    },
    "blinking": true
  }
}
```
Stop the preceding blink while keeping e2 steadily red and e4 steadily blue:

```json
{
  "version": 1,
  "id": "blink-steady",
  "command": "led.stopBlink",
  "params": {}
}
```

```json
{
  "version": 1,
  "id": "blink-steady",
  "ok": true,
  "data": {
    "squares": {
      "e2": 16711680,
      "e4": 255
    },
    "blinking": false
  }
}
```

**led.stopBlink means “stop blinking and leave steady lights”; led.clear means “stop blinking and turn everything off.”** Only one group blinks at a time, with all selected squares sharing one interval. Per-square frequencies are not supported. A new led.blink replaces the old group: with replace:false, old blink squares omitted from the new group remain steadily lit; replace:true clears them. The blink list cannot be empty and its final entries must all be lit. Do not use on:false in led.blink; use led.set to turn squares off first.

Slow hardware can delay toggles; overlapping ticks are skipped, so timing is not hard real-time. Board disconnection, control release, controller disconnection or page exit stops blinking; hardware cleanup requires a working transport. A blink-write failure also stops its timer and broadcasts error, without guaranteeing the LEDs are physically off.

### 6.8 Reading responses and handling errors

Successful data.squares is the **complete requested state** stored by the server, not just the patch and not a sensor readback. Unlit squares are absent. Values are packed decimal RGB integers: `(R << 16) | (G << 8) | B`, e.g. red 16711680, green 65280, blue 255, white 16777215. JSON does not accept numeric literals such as `0xFF0000`. Requests use rgb arrays or color names; do not copy response integers into request color fields.

blinking:true indicates that the blink timer has started. squares retains the target colors even during the off phase. There are no per-tick LED events or led.getState command. Success means the transport accepted the write; verify actual output on the board. Connection-state changes invalidate the cached state, so old responses must not be treated as current LED state.

| Scenario | Error / action |
| --- | --- |
| Board not connected | board_disconnected; connect it first |
| No LED support on this connection | unsupported; inspect capabilities.led.supported |
| Red RGB sent to monochrome, or an unadvertised palette color | unsupported_color; choose a legal color for colorMode |
| Both color and rgb on one lit entry; out-of-range RGB; empty squares; uppercase coordinate; invalid interval | invalid_params; correct the request |
| Another client owns control | controller_busy; wait for release |
| LED write fails | board_write_failed; check communication; this client may still own control |
| Board/session changes while queued or writing | board_changed or session_changed; refresh state, and do not assume the write never happened |

For example, sending RGB [255,0,0] in monochrome mode produces:

```json
{
  "version": 1,
  "id": "mono-red-invalid",
  "ok": false,
  "error": {
    "code": "unsupported_color",
    "message": "The active transport cannot produce this color."
  }
}
```

## 7. All events

| event | data | Recipients |
| --- | --- | --- |
| hello | clientId plus all `board.info` data fields | Newly connected client |
| board.fen | fen, sequence, boardSession, timestamp | Subscribed clients |
| board.state | All `board.info` data fields | All clients |
| session.changed | {"controllerId":"client-1"} or {"controllerId":null} | All clients |
| clock.state | supported, state, lastButton, clockSession | All clients; also a snapshot after subscribing |
| clock.button | button, pressed, timestamp, sequence, clockSession | Clock-button subscribers |
| error | e.g. {"code":"board_write_failed"}; no id/message | All clients |

Example hello:
```json
{
  "version": 1,
  "event": "hello",
  "data": {
    "clientId": "client-1",
    "protocolVersion": 1,
    "boardSession": 1,
    "model": "general",
    "state": "connected",
    "controllerId": null,
    "capabilities": {
      "readFen": true,
      "move": {"supported": false, "setFen": false, "stop": false},
      "led": {
        "supported": true,
        "colorMode": "monochrome",
        "palette": {},
        "blink": true
      },
      "clock": {
        "supported": true,
        "setActiveSide": true,
        "buttonEvents": true
      }
    },
    "coordinates": "a8-h8,...,a1-h1; fixed physical orientation",
    "clock": {
      "supported": true,
      "state": "connected",
      "lastButton": null,
      "clockSession": 2
    }
  }
}
```

## 8. Error codes

| code | Meaning |
| --- | --- |
| `invalid_json` | Malformed JSON or a non-object top-level value. |
| `invalid_request` | Invalid version, id, command or params envelope. |
| `invalid_params` | Invalid LED parameters, invalid `side` for `clock.setActiveSide`, or non-boolean, non-null `strictMode` or `isReverse` for `move.setFen`. |
| `invalid_fen` | `move.setFen` requires a nonempty, eight-rank piece placement. Missing, malformed, empty or full six-field FEN targets are rejected. |
| `unknown_command` | Unrecognized command. |
| `board_disconnected` | Physical board is disconnected. |
| `board_changed` | Board connection epoch changed while queued; refresh state before retrying. |
| `fen_unavailable` | Board connected, but no valid position report yet. |
| `controller_busy` | Another client owns control. |
| `not_controller` | A non-owner called session.release. |
| `unsupported` | The device does not support the requested LED, Move motion or clock function. |
| `unsupported_color` | Color is not supported by the active transport. |
| `board_write_failed` | LED or Move write failed; may also appear as an asynchronous event. |
| `session_changed` | Service, control or board changed during an awaited write; hardware may already have received it. |
| `operation_failed` | Unclassified operation failure; may also be asynchronous. |
| `board_read_failed` | Asynchronous only: enabling or reading real-time FEN failed. |
| `server_error` | Asynchronous only: server listener error. |
| `clock_disconnected` | Clock hardware is disconnected, independently of the chessboard. |
| `clock_changed` | Clock connection epoch changed while queued or writing; refresh state before retrying. An in-flight write may already have taken effect. |
| `clock_write_failed` | Hardware write failed or the requested side was not confirmed. |
| `clock_read_failed` | Asynchronous only: clock connection or button stream failed. |

## 9. Transport limits

| Item | Limit |
| --- | --- |
| Concurrent clients | 16 |
| Pending requests per client | 32 |
| Text message length | 16,384 UTF-16 code units |
| Binary, oversized text or queue overflow | Close 1008, reason Message limit exceeded |
| Page exit or server stop | Close 1001, reason Page closed or service stopped |
| Wrong path, inactive server or too many clients | HTTP 503 before upgrade; an upgrade race can also close after acceptance |
| Ordinary HTTP request | 426 at the valid path; WebSocket Upgrade required |
| Liveness | WebSocket ping every 20 seconds; browser automatically sends pong. No JSON ping command |

## 10. Using the HTML tester

Download [the standalone tester](board_websocket_tester_en.html) and open the saved HTML file in a browser. It includes the board renderer, styles, SVG pieces and license notices. No build step or external assets are required. Logs stay in the browser unless you export them.

1. Start sharing on the Companion. Enter the displayed `ws://` address or `IP:port` in the tester and click **Connect**.
2. For the clock, click **Get clock info** and **Subscribe to buttons**, then alternate the physical buttons. For the chessboard, click **Subscribe to positions** and move a piece.
3. Check the event log for `clock.button` or `board.fen`. The tester keeps up to 500 log entries and can export them as JSON.

If the browser blocks a local file from accessing the network, place the HTML file in its own folder and run this command there.

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

Open `http://127.0.0.1:8765/board_websocket_tester_en.html` and allow local network access if prompted. Port 8765 serves the test page on your computer. The WebSocket address still points to the Companion, usually on port 8888. Use the downloaded file or local HTTP because the tester blocks connections from HTTPS pages to plain `ws://` endpoints.

### Running the protocol tests

Run the tests only when no client holds control and no game is in progress.

- **Run protocol tests** claims control, checks a second client's read access and control conflicts, and tests supported LEDs and blinking. On a connected clock it switches both sides and tries to restore the previous side if known. It then releases control and clears LEDs.
- Physical Move tests are opt-in. Check the target position before enabling them. The tests send a target and then a stop request. They do not restore the original position.
- Unsupported or unavailable features are reported as skipped. Verify physical button presses, LED colors, movement and reconnection on the device. A successful write alone cannot verify a physical outcome.
- The raw request field also accepts invalid JSON for error testing. Use a fresh string or integer ID to match each response. A timeout does not cancel a request already sent.

## 11. Minimal client

Replace the example address with the one shown on your Companion. This JavaScript client listens for clock presses and physical positions without taking control. Omit `board.subscribe` if you only need the clock.

```javascript
const ws = new WebSocket('ws://192.168.1.100:8888/');
let id = 0;
function send(command, params = {}) {
  ws.send(JSON.stringify({ version: 1, id: ++id, command, params }));
}

ws.onmessage = ({ data }) => {
  const message = JSON.parse(data);
  if (message.event === 'hello') {
    if (message.data.capabilities.clock?.buttonEvents) {
      send('clock.subscribe');
    }
    send('board.subscribe');
  }
  console.log(message);
};
```

Call `ws.close()` when finished. After reconnecting, wait for the new `hello` and subscribe again.

## 12. Clock buttons

Clock and chessboard connections are independent. The `clock` object in `hello`, `board.info` and `board.state` describes the clock connection. The top-level `state` describes the chessboard. A disconnected chessboard does not prevent clock control.

Check `capabilities.clock` for the booleans `supported`, `setActiveSide` and `buttonEvents`. A supported clock can be temporarily disconnected. Check `clock.state` before switching sides.

### 12.1 Commands

| Command | Parameters | Result |
| --- | --- | --- |
| `clock.info` | `{}` | Returns `supported`, `state`, `lastButton` and `clockSession` without acquiring control. |
| `clock.subscribe` | `{}` | Returns `{"subscribed":true}`, then sends one `clock.state` snapshot and subsequent physical `clock.button` events. |
| `clock.unsubscribe` | `{}` | Returns `{"subscribed":false}`. Broadcasts and control ownership are unchanged. |
| `clock.setActiveSide` | `{"side":"left"}` or `{"side":"right"}` | Acquires control if free and returns the clock state with `confirmed: true` after a successful switch. |

When `clock.info` reports `supported: false`, `clock.subscribe` and `clock.setActiveSide` return `unsupported`. You can still call `clock.unsubscribe`. A supported clock accepts subscriptions while disconnected, but switching returns `clock_disconnected`.

Left and right refer to the physical buttons as you face the screen. Your client decides which player is on each side. Only lowercase `left` and `right` are accepted. Switching sides does not change the game, set a timer or simulate a physical button press.

To listen for presses, send this request.

```json
{"version":1,"id":"clock-listen","command":"clock.subscribe","params":{}}
```

To switch to the right side, send the following request. This changes the physical clock and can acquire exclusive control.

```json
{
  "version": 1,
  "id": "clock-right",
  "command": "clock.setActiveSide",
  "params": {
    "side": "right"
  }
}
```

```json
{
  "version": 1,
  "id": "clock-right",
  "ok": true,
  "data": {
    "supported": true,
    "state": "connected",
    "lastButton": "right",
    "clockSession": 2,
    "confirmed": true
  }
}
```

### 12.2 State and physical button events

- `state` is `disconnected`, `connecting` or `connected`.
- `lastButton` is the last known side, `left` or `right`. A confirmed switch also updates it. It is null when the side is unknown or the clock is disconnected. Your client tracks which player's timer is running.
- `clockSession` increases on service starts and clock connection changes. It can reset when the page reopens. Board reconnections leave it unchanged.
- `clock.state` is broadcast on connection changes and confirmed switches. It can arrive before the command response. Use `clock.info` to read the cached state.
- `clock.button` reports physical direction changes to subscribers. Repeated reports of the same direction are suppressed. Only `pressed: true` is reported. There are no release or long-press events. Subscriptions survive clock reconnections without replaying earlier presses.
- `sequence` counts reported physical button events. `timestamp` is Unix time in milliseconds. The `board.fen` timestamp uses an ISO 8601 string.

```json
{
  "version": 1,
  "event": "clock.button",
  "data": {
    "button": "left",
    "pressed": true,
    "timestamp": 1791619200000,
    "sequence": 1,
    "clockSession": 2
  }
}
```

### 12.3 Confirmation, failures and lifecycle

The clock processes switches in order, spacing writes at least 200 ms apart. It checks the reported side every 50 ms for up to 10 checks. A response with `confirmed: true` means the last known side matched the requested side. If the requested side was already active, this can happen without a new hardware report. If the write fails or the side cannot be confirmed, the server returns `clock_write_failed`. You may still hold control.

A change of clock connection invalidates queued switches. If a write is interrupted, `clock_changed` or `session_changed` may be returned even when the clock received the command. Check `clock.info` before retrying. Closing the page cancels pending switches and waits for active writes. Neither closing the page nor calling `session.release` resets the active side.

## 13. Chessnut Move piece movement

Check `capabilities.move` in `board.info`, `hello` or `board.state`. Only Chessnut Move reports `supported`, `setFen` and `stop` as true. The chessboard must also be connected.

### 13.1 `move.setFen`

Send the target piece placement after computing the move in your client. The server accepts only the piece-placement field of FEN. It does not interpret UCI or SAN, check move legality or generate physical position events from commands. The display follows actual reports from the board.

```json
{
  "version": 1,
  "id": "move-1",
  "command": "move.setFen",
  "params": {
    "fen": "rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR",
    "strictMode": false,
    "isReverse": false
  }
}
```

This target is the initial position after e2–e4. Ensure the target matches the actual set of physical pieces.

| Parameter | Meaning |
| --- | --- |
| `fen` | Required string: eight piece-placement ranks, exactly eight squares each, with at least one piece. Full FEN, empty targets and malformed placement return `invalid_fen`. To stop movement, send `move.stop`. |
| `strictMode` | Optional boolean, false when omitted or null. Enables strict mode on the board. The server does not check chess legality. |
| `isReverse` | Optional boolean, false when omitted or null. Rotate the target placement 180 degrees before encoding. Does not change display, LED or physical-report coordinate conventions. |

Successful response:
```json
{
  "version": 1,
  "id": "move-1",
  "ok": true,
  "data": {
    "accepted": true,
    "fen": "rnbqkbnr/pppppppp/8/8/4P3/8/PPPP1PPP/RNBQKBNR",
    "strictMode": false,
    "isReverse": false
  }
}
```

`accepted: true` confirms that the command was sent. **The pieces may still be moving.** Send `board.subscribe` and compare incoming `board.fen` reports with the target. If `isReverse` is true, rotate the expected position by 180 degrees before comparing. There is no completion event, progress query or motion-target queue. Successive requests are written in order without waiting for the previous physical target to complete. Intermediate lift/place reports follow the existing reporting rules.

### 13.2 `move.stop`

```json
{"version":1,"id":"move-2","command":"move.stop","params":{}}
```

Successful `data` is `{"accepted":true}`, indicating the stop command was sent. It does not release ownership, clear LEDs, update the display, fabricate FEN, or confirm that hardware stopped. Other clients cannot stop the current owner's movement.

### 13.3 Ownership, errors and lifecycle

Both commands require a connected Move board and acquire idle control, sharing the owner with LEDs and clock. Non-Move boards return `unsupported`; disconnected Move returns `board_disconnected`; another owner produces `controller_busy`; invalid options produce `invalid_params`; write failures produce `board_write_failed`. Connection/session changes during a write produce `board_changed` or `session_changed`; hardware may already have acted. Validation failures neither claim control nor write hardware.

On `session.release`, controller disconnect, service shutdown or leaving the page, in-flight writes finish before a best-effort stop of session-issued Move motion, LED cleanup and ownership release. The clear-lights button and `led.clear` alone do not stop motion. A disconnected board cannot be guaranteed to receive stop; reconnecting within the same service instance retries pending stop without replaying old targets. Cleanup failures report `error` / `board_write_failed`; a release response is not physical stop confirmation. Request timeouts do not cancel commands already sent.

### 13.4 HTML tester

The Move panel provides target FEN, strictMode, isReverse, execute and stop controls, disabled when unsupported or disconnected. Automated tests check parameter/ownership errors without moving pieces by default. Opt into physical Move tests to send the panel's target and immediately stop, checking responses only. Use manual controls and physical-FEN subscriptions to verify actual movement, reversed targets and mid-motion stopping; also verify release, disconnect and page exit on hardware. Tests do not restore the original physical position.
