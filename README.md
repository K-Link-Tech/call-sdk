# @klink.cloud/call-sdk

Headless JavaScript phone-call SDK for the K-Link Customer Support Platform.

It lets your application place and receive calls through your K-Link telephony
extension **without** exposing PBX credentials to the browser user. The SDK
authenticates against the K-Link public API with an API token, resolves the
extension's webphone credentials server-side, and then drives the WebRTC call
engine locally. No UI is included — you bring your own.

## Install

```bash
npm install @klink.cloud/call-sdk
```

Zero runtime dependencies — the telephony engine is bundled inside the
package and loaded lazily on `init()`. The SDK picks the engine for the phone
system your workspace runs on; your code is the same either way. Workspaces
on K-Link's newer phone system need version 0.2.0 or later.

## Prerequisites

1. A K-Link **API token** — create one under **Settings → API Tokens**
   (`kpt_...`). Treat it like a password; on the web it should be delivered
   to the page by your backend, not hard-coded.
2. The member you connect as must have a **telephony extension** assigned in
   K-Link (Settings → Phone Extension).
3. Microphone permission in the browser.

## Quick start

```ts
import { KlinkCallSdk } from '@klink.cloud/call-sdk'

const sdk = await KlinkCallSdk.init({
	userEmail: 'agent@yourcompany.com',
	accessToken: 'kpt_xxxxxxxxxxxxxxxx',
	// apiBaseUrl: 'https://apigw.klinkcx.com',  // default
})

// ── events ──────────────────────────────────────────────
sdk.on('registeredChange', ({ registered }) => {
	console.log('extension registered:', registered)
})

sdk.on('incoming', ({ call }) => {
	console.log('ringing from', call.number)
	// auto answer:
	sdk.answer(call.callId)
})

sdk.on('sessionStarted', ({ call }) => console.log('call started', call))
sdk.on('sessionEnded', ({ callId, cause }) => console.log('ended', cause))
sdk.on('error', ({ scope, detail }) => console.error(scope, detail))

// ── controls ────────────────────────────────────────────
await sdk.call('+6591234567')

const [active] = sdk.getCalls()
if (active) {
	sdk.mute(active.callId)
	sdk.unmute(active.callId)
	sdk.hold(active.callId)
	sdk.unhold(active.callId)
	sdk.dtmf(active.callId, '1')
	sdk.hangup(active.callId)
}

// ── teardown ────────────────────────────────────────────
await sdk.destroy()
```

## API

### `KlinkCallSdk.init(config)`

| Option | Type | Default | Description |
|---|---|---|---|
| `userEmail` | `string` | — (required) | K-Link member email whose extension to use |
| `accessToken` | `string` | — (required) | K-Link API token (`kpt_...`) |
| `apiBaseUrl` | `string` | `https://apigw.klinkcx.com` | Public API origin |
| `requestTimeoutMs` | `number` | `15000` | Credential-fetch timeout |

Returns `Promise<KlinkCallSdk>`. Throws `KlinkCallSdkError` with `code`:
`invalid_config` · `auth_failed` · `extension_not_found` ·
`extension_not_provisioned` · `telephony_unavailable` · `network_error` ·
`init_failed`.

`telephony_unavailable` (since 0.2.0) means the workspace's phone system is
not set up or did not answer. Retrying later can help; changing the request
cannot.

### Events

| Event | Payload | When |
|---|---|---|
| `ready` | — | Engine started, registration in progress |
| `incoming` | `{ call }` | Inbound call ringing |
| `sessionStarted` | `{ call }` | Call established / dialing |
| `sessionEnded` | `{ callId, cause }` | Call ended |
| `recordingChanged` | `{ call }` | `call.recordStatus` changed (since 0.4.0) |
| `remoteStream` | `{ callId, stream }` | Remote call audio available |
| `connected` / `disconnected` | — | PBX socket transport state |
| `registeredChange` | `{ registered }` | SIP registration state |
| `registrationFailed` | `{ code, message }` | Registration rejected |
| `error` | `{ scope, detail }` | Runtime errors |
| `destroyed` | — | After `destroy()` |

`on(event, fn)` returns an unsubscribe function. `once` and `off` are also
available.

### Call controls

`call(number)` · `answer(callId)` · `reject(callId)` · `hangup(callId)` ·
`hold/unhold(callId)` · `mute/unmute(callId)` · `dtmf(callId, tones)` ·
`attachAudio(element)` · `getCalls()` · `isRegistered` · `destroy()`

### Call transfer (since 0.3.0)

| Method | What it does |
|---|---|
| `blindTransfer(callId, number)` | Hands the other party to `number` without speaking to that person first. The call ends for this phone. |
| `startAttendedTransfer(callId, number)` | Puts the call on hold and dials `number` as a consult call. Resolves with the consult call. |
| `completeAttendedTransfer(consultCallId)` | Joins the caller on hold to the person on the consult call. Both calls end for this phone. |
| `cancelAttendedTransfer(consultCallId)` | Hangs up the consult call and takes the original call off hold. |

```ts
// Blind: the caller goes straight to 1002.
sdk.blindTransfer(active.callId, '1002')

// Attended: speak to 1002 first, then hand the caller over, or go back.
const consult = await sdk.startAttendedTransfer(active.callId, '1002')
sdk.completeAttendedTransfer(consult.callId)
// or: sdk.cancelAttendedTransfer(consult.callId)
```

- The consult call is an ordinary call in `getCalls()` and in the events
  (`sessionStarted`, `remoteStream`, `sessionEnded`). Its `CallInfo` has
  `isTransfer: true` and `transferParentCallId`, the `callId` of the call
  being transferred, so your interface can show it as a consult call.
- Complete the transfer once the person on the consult call has answered.
- If the consult call ends by itself (declined, no answer), the original
  call stays on hold. Take it back with `unhold(callId)`.
- `startAttendedTransfer` throws `KlinkCallSdkError` with code
  `transfer_failed` when the call cannot be transferred or the consult call
  cannot be started; the original call is then taken off hold again. The
  other three methods return `false` when the call they name does not exist
  or is not a consult call.
- With `attachAudio()`, audio follows the call you are speaking on: the
  consult call while it is up, the original call again after a cancel.

### Pause and resume recording (since 0.4.0)

For the part of a call that must not be recorded, such as a caller reading
out card details.

| Method | What it does |
|---|---|
| `pauseRecording(callId)` | Pauses the recording of the call. Resolves with the call once the phone system has confirmed. |
| `resumeRecording(callId)` | Resumes a paused recording. Resolves with the call once the phone system has confirmed. |

```ts
sdk.on('recordingChanged', ({ call }) => showRecordingBadge(call.recordStatus))

try {
  await sdk.pauseRecording(active.callId) // confirmed: safe to take the card
  // ... the caller reads out the card details ...
  await sdk.resumeRecording(active.callId)
} catch (err) {
  // KlinkCallSdkError: the recording was NOT changed. Do not take the card.
}
```

- `CallInfo.recordStatus` is `'recording'`, `'paused'` or `'stopped'`. A call
  is `'stopped'` until it is answered. Whether calls are recorded at all is a
  setting of your workspace's phone system: the SDK pauses and resumes a
  recording, it does not start or stop one.
- The recording is one file with the paused part left out.
- Wait for the promise before the sensitive part starts. `recordStatus`
  only changes, and `recordingChanged` only fires, after the phone system
  has confirmed.
- Both methods throw `KlinkCallSdkError`. Code `recording_failed`: the call
  is not being recorded (or, for resume, not paused), the extension is not
  allowed to pause recordings, another change for the same call is still
  waiting, or the phone system refused or did not confirm within 5 seconds.
  `auth_failed`, `telephony_unavailable` and `network_error` mean what they
  mean for `init()`. After an error, `recordStatus` still shows the last
  confirmed state.
- Pausing a recording that is already paused, or resuming one that is
  running, resolves at once and sends nothing.
- A recording paused or resumed somewhere else (on a desk phone, by a
  supervisor) is reported by `recordingChanged` where the phone system tells
  the SDK about it.
- Depending on your workspace's phone system, the SDK either sends the
  request on the call itself or asks the K-Link API with your API token. In
  the second case the token needs the `telephony:sdk` scope, which the
  credentials already need.

## Audio (required)

The SDK renders no UI, but it can manage call audio for you — pass it an
`<audio>` element once and remote streams are piped in and released
automatically:

```ts
sdk.attachAudio(document.querySelector('audio')!)
```

Prefer to control playback yourself? Listen for the `remoteStream` event:

```ts
sdk.on('remoteStream', ({ callId, stream }) => {
	myAudioElement.srcObject = stream
})
```

Without one of these, calls connect but stay silent. See
[`examples/basic`](examples/basic) for a complete working app.

## Example app

A minimal framework-free test UI lives in [`examples/basic`](examples/basic)
(it installs the published `@klink.cloud/call-sdk` from npm):

```bash
cd examples/basic
pnpm install && pnpm dev            # → http://localhost:5173
```

## Build from source

```bash
cd call-sdk
pnpm install
pnpm build       # dist/index.js (ESM) + dist/index.cjs (CJS) + d.ts
```

## Security notes

- Rotate or revoke API tokens from **Settings → API Tokens** at any time;
  in-flight SDK instances keep working until their phone login expires, but
  new `init` calls with a revoked token fail with `auth_failed`.
- The API token is never written to storage. Where the workspace's phone
  login is short-lived, the SDK keeps the token in memory until `destroy()`
  and uses it to renew that login and to pause or resume recordings;
  otherwise it is used once, in `init()`.
  Call `destroy()` when the user signs out.
- Issue one API token per integration so a leak is independently revocable.
- The SDK only ever reads extensions belonging to the token's own tenant.
