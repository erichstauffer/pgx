# PGX, the Physical Goods Exchange, version 1

Version 1, accepted December 8, 2026. Claude drafted it on December 5, and Erich accepted every choice in the table at the end. Both servers speak it: the Laundry Monitor app (laundry.physical-goods.com) and Home OS (home.physical-goods.com). No board does yet. Once a device ships speaking version 1, changes follow section 10. PGX is the device protocol of Physical Goods, published in its own repository, [erichstauffer/pgx](https://github.com/erichstauffer/pgx), under the [Creative Commons Attribution 4.0 International license](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0): anyone may use it, change it and build on it, with credit. Until December 8 it was "the Physical Goods device protocol", `DEVICE-PROTOCOL.md` in the physical-goods repository.

**A device checks in over HTTPS on a timer. One request carries who it is, how it is, what its sensors read and what happened. One answer carries what the server has stored, the time, the device's settings and any firmware update. That one exchange is the whole protocol.**

It is stage A of the [Home OS plan](https://github.com/erichstauffer/physical-goods/blob/main/HOME-OS-PLAN.md), whose section 4 set these rules. The laundry boards are the first devices to speak it. Nothing in the messages says washer, laundry or home.

- "Must" is a rule. "May" is allowed. "Should" is the default unless there is a reason.
- Example exchanges are files in [`v1/examples/`](v1/examples/), listed in section 12.

## 1. What it covers

| In version 1 | Not in version 1 |
|---|---|
| A Physical Goods device sending up to a server | Commands down to a device |
| Sensor readings as summaries, events and device health | Other makers' devices |
| Settings and firmware update offers coming back | Pictures and sound |
| | How a device is registered or gets its Wi-Fi details |

The things on the right have a reserved place in section 11.

## 2. The words

| Word | Meaning |
|---|---|
| Device | A board that reports. It has an ID and a key. |
| Boot | One run of a device, from power-on or restart until the next. |
| Signal | A named run of readings from one sensor on the device. |
| Batch | A stretch of one signal's values, sent together. |
| Event | Something that happened at one moment. |
| Item | A batch or an event. Items are what the server stores once. |
| Check-in | One request from a device, and its answer. |

A device doesn't know what it is attached to or whose home it is in. The server knows both. So the messages never name an asset, a home or a person.

## 3. The request

```
POST {server}/api/device/v1/checkin
Authorization: Bearer {device key}
Content-Type: application/json
```

- **HTTPS only.** The device must check the server's certificate.
- **`{server}` is a device setting,** beside the key. Pointing a board at another server is a change to those two values and nothing else.
- **A device must not follow a redirect.** A redirect to another host would hand that host the key.
- **The key goes in the header,** never in the address and never in a log.

### The envelope

Every check-in has the same outer shape.

| Field | Type | Required | Meaning |
|---|---|---|---|
| `protocol` | integer | yes | Always `1`. |
| `device` | string | yes | The device's ID, such as `LM-001`. Letters, digits and hyphens, up to 32 characters. It must be the device the key belongs to. |
| `boot` | string | yes | A random value made fresh at every start, 8 or more hex characters. |
| `uptime` | integer | yes | Whole seconds since this boot, at the moment of sending. |
| `clock` | integer or `null` | yes | The device's clock, as Unix time in whole seconds. `null` if the clock has never been set. |
| `firmware` | string | yes | The firmware version, such as `0.3.0`. |
| `health` | object | no | How the device is. See below. |
| `signals` | array | no | Batches. May be empty or left out. |
| `events` | array | no | Events. May be empty or left out. |

A check-in with no signals and no events is still worth sending. It is how the server knows the device is alive.

### Health

| Key | Type | Meaning |
|---|---|---|
| `wifi_rssi` | integer | Wi-Fi signal strength in dBm, such as `-61`. |
| `dropped` | integer | Items thrown away since this boot because the device's buffer was full. |
| `reset_reason` | string | Why the device last started: `power_on`, `software`, `watchdog`, `panic`, `brownout` or `other`. |

A device may add keys of its own. The server stores them.

### A batch

| Field | Type | Required | Meaning |
|---|---|---|---|
| `seq` | integer | yes | The item's sequence number. See section 5. |
| `name` | string | yes | The signal's name on this device, such as `motion`. A device with two sensors uses two names. |
| `kind` | string | yes | What is being measured, from the list in section 8. |
| `unit` | string | yes | The unit of each value. |
| `stat` | string | yes | How each value sums up its slot: `rms`, `mean`, `min`, `max`, `last` or `count`. |
| `every` | number | yes | Seconds from one value to the next. |
| `start` | integer | yes | When the first value's slot began, as uptime seconds in this boot. |
| `values` | array | yes | Numbers, oldest first. A `null` means that slot had no reading. |

- A batch covers the time from `start` to `start` plus `every` times the number of values.
- Two batches of the same signal in one boot must not overlap. A gap between them is allowed, and the server shows it as a gap.
- A value should carry no more than four decimal places.

### An event

| Field | Type | Required | Meaning |
|---|---|---|---|
| `seq` | integer | yes | The item's sequence number. |
| `type` | string | yes | What happened, from the list in section 9. |
| `at` | integer | yes | When it happened, as uptime seconds in this boot. |
| `signal` | string | no | The signal it is about, by name. |
| `expires_after` | integer | no | Seconds after `at` when the event is no longer worth acting on. |

An event may carry more fields that belong to its type. An event's ID is its device, boot and sequence number together. The server builds it, so a device never makes up an ID.

## 4. Time

**A device stamps everything in uptime, the seconds since it started.** It never stamps an item with the clock.

- Uptime is always there, even before the device has joined Wi-Fi. The clock isn't.
- The clock can jump when it is set. Uptime only counts up.
- Each check-in sends `uptime` and `clock` together, which is all the server needs to turn every stamp in that boot into a real time.

The server's rule: use the device's clock when it has one and it is within two minutes of the server's own. Otherwise use the moment the check-in arrived. Either way the server also records when each check-in arrived.

A device may set its clock from `time` in the answer if it has no better source.

## 5. Sequence numbers, and sending twice safely

- **One counter per boot.** It starts at 1 and goes up by one for each item, batches and events alike.
- **Oldest first.** A check-in carries the items the server hasn't acknowledged, in order, up to the limits in section 7.
- **The server stores an item once.** It knows an item by device, boot and sequence number. An item it already has is ignored, and that is not an error.
- **All or nothing.** The server stores a check-in's items together or not at all.
- **The answer's `ack`** is the highest sequence number the server holds for this boot, or `0` if it holds none.
- **The device forgets items up to `ack`** and keeps the rest for the next check-in.

So a check-in that got through but whose answer was lost is simply sent again, and nothing is stored twice.

**When the buffer is full,** the device throws away its oldest items and counts them in `health.dropped`. The server then sees a gap, and shows it as one.

**After a restart,** items that were never sent are gone. Version 1 doesn't ask a device to keep them through a restart.

## 6. The answer

```json
{
  "protocol": 1,
  "ack": 61,
  "time": 1801494246,
  "settings": { "version": 3, "checkin_every": 60 },
  "update": null
}
```

| Field | Type | Always there | Meaning |
|---|---|---|---|
| `protocol` | integer | yes | Always `1`. |
| `ack` | integer | yes | Section 5. |
| `time` | integer | yes | The server's clock, as Unix time in whole seconds. |
| `settings` | object | yes | The device's settings. See below. |
| `update` | object or `null` | yes | A firmware offer, or `null`. See below. |
| `rejected` | array | no | Items the server could not store. See below. |

### Settings

The server sends the full settings every time. The device applies them only when `version` differs from the one it holds.

| Key | Type | Meaning |
|---|---|---|
| `version` | integer | Goes up each time the settings change. |
| `checkin_every` | integer | Seconds between check-ins, from 10 to 3600. The default is 60. |
| `rules` | object | Optional. Settings for logic that runs on the device, by rule name. What sits under each name belongs to that rule. |

A device must ignore a setting whose value is out of range, and keep the value it had.

### A firmware offer

```json
"update": {
  "version": "0.4.0",
  "url": "https://…/api/device/v1/firmware/0.4.0",
  "sha256": "9f2c…",
  "size": 1184256
}
```

The device downloads the file with the same key, checks the size and the SHA-256, installs it and restarts. Its next check-in reports the new `firmware`. A device must not install a file whose checksum is wrong. The first use is laundry phase 4.

### Rejected items

If one item is wrong, such as a batch whose values aren't numbers, the server stores the rest, lists the bad one, and still moves `ack` past it:

```json
"rejected": [ { "seq": 67, "reason": "values must be numbers or null" } ]
```

The device forgets a rejected item like any other acknowledged one. Sending it again would fail again.

### When the answer isn't 200

The body is `{ "error": "<code>", "message": "<a sentence>" }`.

| Status | Code | Means | The device |
|---|---|---|---|
| 400 | `bad_json`, `bad_envelope` | The request as a whole can't be read. | Keeps its items and tries again next time. After three of these in a row for the same items, it drops them and counts them in `dropped`. |
| 401 | `unknown_key` | No key, or one the server doesn't know. | Keeps its items and keeps checking in at the normal pace. |
| 403 | `key_off`, `wrong_device` | The key is turned off, or belongs to another device. | The same. A key can be turned back on. |
| 413 | `too_large` | The body is over the limit. | Sends half as many items next time. |
| 429 | `too_many` | Too many requests. | Waits the number of seconds in `Retry-After`. |
| 5xx, or no answer | | The server is in trouble or can't be reached. | Keeps its items and tries again at the normal pace. |

A device never retries faster because something failed.

## 7. Pace and limits

| Limit | Value |
|---|---|
| Normal pace | One check-in every `checkin_every` seconds |
| Catching up after an outage | A device with items still waiting may check in again at once, but no more than once every 2 seconds |
| Checking in early | A device may check in early when it has a new event, under the same 2-second limit |
| Request timeout | 10 seconds |
| Body size | 64 KB |
| Items in one check-in | 60 |
| Values in one batch | 600 |
| Any string | 64 characters |

The server accepts at least these. A device stays inside them.

## 8. Kinds of signal

A kind says what is measured, and with what unit.

| Kind | Unit | Usual stat | Meaning |
|---|---|---|---|
| `vibration` | `g` | `rms` | How hard the thing is shaking: acceleration over the slot with gravity taken out, in units of standard gravity. |

That is the whole list for now, because the laundry boards are the only devices. A new kind is added here when a device needs it.

**The server stores a kind it doesn't know.** It doesn't refuse it. The page says the signal isn't recognized yet.

The exact sum behind a `vibration` value is settled in laundry phase 1, from recorded loads.

## 9. Types of event

| Type | When | Its own fields |
|---|---|---|
| `boot` | The device started. It is usually item 1. | None. `health.reset_reason` says why. |
| `state` | Logic on the device decided something changed. First used in laundry phase 4. | `rule`: the rule's name. `state`: the new state, in the rule's own words. `since`: when that state really began, as uptime seconds. |
| `fault` | Something on the device went wrong, such as a sensor that stopped answering. | `what`: a short code. |

For a `state` event, `at` is when the device decided and `since` is when the state began. A rule that waits three still minutes before saying *stopped* sends `since` as the last movement and `at` three minutes later.

**The server stores a type it doesn't know,** as it does with kinds.

## 10. Versions

- **The version is in the address (`/v1/`) and in `protocol`.**
- **Adding is allowed within version 1:** a new optional field, a new kind, a new event type, a new health key, a new error code.
- **Both sides ignore what they don't know.** A device ignores unknown fields in the answer. The server stores unknown fields and never fails on them.
- **Anything else is version 2:** removing a field, changing what one means, or making an optional one required. Version 2 gets its own address.
- **A version stays supported as long as one device speaks it.**

## 11. Reserved

A version 1 device ignores all of these. A version 1 server never sends or expects them.

| Name | Where | Kept for |
|---|---|---|
| `commands` | The answer | Telling a device to do something. |
| `source` | The envelope | A bridge sending on behalf of another maker's device. Left out, it means the device itself. |
| `signals` | Inside `settings` | Changing how a device samples, such as `every`. |

## 12. Example exchanges

Each file in [`v1/examples/`](v1/examples/) holds one request body and the answer it should get. The server's tests, a device simulator and the firmware's tests can all read the same files. No file holds a key.

| File | Shows |
|---|---|
| `01-first-checkin.json` | A device just started, with no clock yet |
| `02-normal-checkin.json` | One minute of one signal |
| `03-catch-up.json` | Four minutes at once, after Wi-Fi came back |
| `04-sent-twice.json` | Example 02 again, which changes nothing |
| `05-state-event.json` | A device deciding for itself, from laundry phase 4 |
| `06-rejected-item.json` | One bad batch among good ones |
| `07-key-off.json` | A key that has been turned off |

The laundry project's recorded loads stay in its own `recordings/` folder. These files are about the protocol, not about laundry.

## 13. Keys

- **A key is 32 random bytes,** written as `pgd1_` followed by 43 base64url characters. The prefix lets a secret scanner spot one that leaked.
- **The server stores only the key's SHA-256,** and shows a key once, when it is made.
- **One device, one key.** Turning one off stops that device alone.
- **A device may have two live keys for a while,** so a key can be replaced without a gap: add the new one, change the device, turn the old one off.
- **The device ID is not a secret.** The key is.

## 14. The device's loop, in words

1. At start: make a boot ID, set the sequence counter to 0, and add a `boot` event.
2. All the time, apart from sending: read the sensor and close a batch of each signal at least once per check-in.
3. When it is time to check in: put together the envelope and the oldest waiting items, inside the limits.
4. Send it. Wait up to 10 seconds.
5. On 200: forget items up to `ack`, apply the settings if their version changed, and look at `update`.
6. On anything else: follow the table in section 6. Never speed up.
7. If items are still waiting, go to 3 after 2 seconds. If not, wait `checkin_every` seconds.

Reading the sensor must never wait on step 4.

## Appendix A. The laundry check-in, checked against this

Everything the [software stack plan](https://github.com/erichstauffer/physical-goods/blob/main/LAUNDRY-MONITOR-SOFTWARE-STACK.md) asks of its check-in, and where it sits here.

| The stack plan's check-in | Here |
|---|---|
| `POST /api/device/v1/checkin` with a key per device | Section 3. The same address. |
| Device ID | `device` |
| Firmware version | `firmware` |
| Boot ID | `boot` |
| Sequence number | `seq`, on each item |
| Uptime | `uptime` |
| Wi-Fi signal | `health.wifi_rssi` |
| Its clock time | `clock` |
| Per-second motion summaries since the last accepted check-in | Batches of a `vibration` signal with `every` of 1 |
| Events such as *stopped*, from phase 4 | A `state` event |
| The answer: highest sequence stored | `ack` |
| The answer: server's time | `time` |
| The answer: settings such as the check-in interval | `settings.checkin_every` |
| The answer: hold times, sent to the board from phase 4 | `settings.rules` |
| The answer: update offer with version, address and checksum | `update` |
| Sending twice is safe | Section 5 |
| Unsent summaries kept when Wi-Fi drops | Section 5, the buffer |
| The key stored as a hash, and one board turned off alone | Section 13 |
| Events with an ID, device, machine, type, timestamp, sequence number and optional expiry | Section 3. The ID is built by the server, and the machine is mapped by the server. |

Two things differed from the stack plan. The first is for stage B to settle. The second was settled on December 8, 2026, when the stack plan was reworded to match:

- **The event's machine is gone.** The server maps a device to what it watches.
- **Sequence numbers are on items, not on the request.** A request that is resent with one more minute added would otherwise look new.

## Appendix B. A check on paper against other sensors

You chose the laundry boards as the only devices. This appendix builds nothing. It writes out what three other sensors would send, to see whether the envelope would need to change. Cut it if "laundry boards only" should cover this too.

**A temperature sensor in a freezer.** One value a minute.

```json
{ "seq": 40, "name": "air", "kind": "temperature", "unit": "C", "stat": "mean",
  "every": 60, "start": 2340, "values": [-18.2] }
```

It fits. A batch of one value is fine.

**A leak sensor on the floor.** Dry for years, then wet once.

```json
{ "seq": 41, "name": "floor", "kind": "leak", "unit": "bool", "stat": "max",
  "every": 60, "start": 2340, "values": [0] }
```
```json
{ "seq": 42, "type": "state", "at": 2371, "signal": "floor",
  "rule": "wet-dry", "state": "wet", "since": 2371 }
```

It fits, and it found something. A leak can't wait up to a minute for the next check-in. That is why section 7 lets a device check in early for a new event.

**A door switch.** It changes at any moment, and rarely.

```json
{ "seq": 43, "type": "state", "at": 2390, "signal": "door",
  "rule": "open-closed", "state": "open", "since": 2390 }
```

It fits, as events alone or with a slow `last` signal beside them.

**What the check found:**

- The envelope didn't change for any of the three. Each needed a new kind and nothing else.
- One rule was added: checking in early for an event.
- One thing is the server's to handle, not the protocol's: a device that checks in once an hour can't be called unavailable after ten minutes. The offline limit has to follow each device's `checkin_every`.

**What it doesn't cover:** a battery device that sleeps for hours, and anything that makes more data than summaries.

## Choices made in version 1, accepted December 8, 2026

| Choice | Why | The other way |
|---|---|---|
| Times are whole seconds of Unix time, not written dates | One integer is easy to make and read on a microcontroller. | Written dates such as `2027-02-01T15:04:05Z` are easier for a person to read in a log. |
| Items are stamped in uptime, not clock time | It works before the clock is set, and a clock jump can't bend the data. | Clock stamps are simpler to read, and wrong whenever the clock is. |
| Sequence numbers are on items | A resent request can grow without confusing the server. | One number per request is simpler. |
| `stat` is required on every batch | A number means nothing until you know how it was summed up. | Make it optional with a default. |
| The settings come back every time | The device needs no logic to ask for them. | Send them only when they change. |
| A bad item is rejected and passed over | One bad batch can't block the ones behind it forever. | Refuse the whole request. |
| Three 400s in a row drop the items | The same reason, for a request the server can't read at all. | Keep them forever and let the buffer fill. |
| A key starts with `pgd1_` | A leaked key can be found by its shape. | Plain random characters. |
| The examples live in this repository | They belong to the protocol, not to one device. | Keep them with the laundry recordings. |

## Not confirmed yet

- **That the board can hold the buffer.** An hour of one signal at one value a second is small, but nobody has measured it on the QT Py.
- **That a 10-second timeout suits HTTPS on the board.** The stack plan says a request takes a second or two.
- **The limits in section 7.** They are reasonable guesses, not measurements.
- **That 64 KB of JSON can be built on the board** in one piece. A catch-up may need fewer items than 60 at a time.
- **How the bootloader behaves after an update.** Carried over from the stack plan.

## Sources

- [Home OS plan](https://github.com/erichstauffer/physical-goods/blob/main/HOME-OS-PLAN.md), section 4 · [long-term plan](https://github.com/erichstauffer/physical-goods/blob/main/LONG-TERM-PLAN.md) · [Laundry Monitor software stack plan](https://github.com/erichstauffer/physical-goods/blob/main/LAUNDRY-MONITOR-SOFTWARE-STACK.md), section 2
