# Events

Browser events for the two embeddable components. Every event below is a `CustomEvent` with `bubbles: true` and `composed: true`.

The hosted page is not in this list. It does not give your application these events. On that product the browser follows `redirectUrl`, documented in [hosted-web.md](hosted-web.md).

Events tell your page what happens in the browser while the SDK runs. They do not deliver the transaction results. Your server is notified by the [webhook](integration-guide.md#webhook-notification) and retrieves the results with the API: [Retrieve the transaction results](integration-guide.md#retrieve-the-transaction-results).

A summary of every event next to the attributes and methods is in the [API reference](api.md#events).

## Where to listen

| Product | Listen here | Events |
|---------|-------------|--------|
| `<become-kyc-sdk>` | The custom element, or `document` on the same page | `become-kyc:ready`, `become-kyc:event`, `become-kyc:error`, `become-kyc:warning` |
| `<become-button>` | The button element | `become:ready`, `become:result`, `become:ocr`, `become:userFinishedSdk`, `become:exitedSdk`, `become:errorSdk`, `become:stepLifecycleEvent`, `become:documentCaptured`, `become:livenessResult` |

```javascript
const sdk = document.querySelector('become-kyc-sdk');

sdk.addEventListener('become-kyc:event', (event) => {
  const { action, payload } = event.detail;
});
```

That listener applies only to a page that includes `<become-kyc-sdk>`. It does not receive anything from the hosted verification URL, including when that URL is shown in an iframe.

## `<become-kyc-sdk>` events

### Event Names

| Name | When |
|------|------|
| `become-kyc:ready` | SDK mounted successfully |
| `become-kyc:event` | Business logic events (see actions below) |
| `become-kyc:error` | Fatal or token errors |
| `become-kyc:warning` | Non-critical initialization warnings |


---

### `become-kyc:ready`

Emitted after the SDK has resolved configuration and mounted.

```typescript
{
  version: string;
  contractId: string;
  flow: 'onboarding' | 'reverification' | 'ocr';
}
```

---

### `become-kyc:event`

Emitted for business logic events. The `action` field identifies the event type.

#### Actions

| Action | When Emitted |
|--------|--------------|
| `stepLifecycleEvent` | Step lifecycle transition |
| `documentCaptured` | One document side was captured |
| `livenessResult` | One liveness validation attempt finished |
| `stepChange` | Current step changed |
| `result` | The API accepted the verification submission |
| `ocr` | The verification API accepted the OCR request (HTTP 200) |
| `atdpDeclined` | User declined data treatment terms |
| `exitedSdk` | SDK exited/closed |
| `userFinished` | The person closed the result screen, after `result` or `ocr`, or after a final error |

#### `stepLifecycleEvent` Payload

```typescript
{
  action: 'stepLifecycleEvent';
  payload: {
    step: string;
    userId?: string;
    contractId: string;
    status: 'initiated' | 'completed' | 'retried' | 'error';
    timestamp?: string; // ISO 8601
  };
}
```

**Status values:**
- `initiated` — Step started (component mounted)
- `completed` — Step finished successfully
- `retried` — Step is being retried (user clicked retry)
- `error` — Step failed with non-retryable error

**Steps that emit lifecycle events:**
`intro`, `atdp`, `contactValidation`, `documentType`, `countrySelection`, `capture`, `liveness` (retried on liveness error, selfie validation retry), `result` (retried on 5xx error, error on non-retryable).

#### `documentCaptured` Payload

Emitted once per document side, when that side is captured. It does not wait for the capture step to finish. Automatic and manual capture emit it the same way. A single-sided document or a passport emits only `front`. Capturing again after a retry emits it again.

```typescript
{
  action: 'documentCaptured';
  payload: {
    side: 'front' | 'back';
    userId?: string;
    contractId: string;
    timestamp: string; // ISO 8601
  };
}
```

#### `livenessResult` Payload

Emitted for each automatic liveness attempt, with the validation outcome. `livenessType` names the liveness method of your contract; treat it as informational. It is separate from `stepLifecycleEvent` for `liveness`, which only reports that the step started or finished. Manual selfie capture does not emit it.

```typescript
{
  action: 'livenessResult';
  payload: {
    status: 'success' | 'failed';
    livenessType: 'active' | 'active-redirect';
    userId?: string;
    contractId: string;
    timestamp: string; // ISO 8601
  };
}
```

#### `stepChange` Payload

`stepId` is on `event.detail` itself. This action has no `payload`.

```typescript
{
  action: 'stepChange';
  stepId: string;
}
```

#### `result` Payload

Emitted when the API accepts the verification submission. `data` is the response to that submission. It is not the transaction result: retrieve that with the API. See [Retrieve the transaction results](integration-guide.md#retrieve-the-transaction-results).

```typescript
{
  action: 'result';
  payload: {
    flow: 'onboarding' | 'reverification';
    userId: string;
    contractId: string;
    data: unknown; // Response to the verification submission
  };
}
```

#### `atdpDeclined` Payload

When your contract requires the person to acknowledge the terms (the checkbox on that step), the step has no decline button and this event is not emitted.

```typescript
{
  action: 'atdpDeclined';
  payload: {
    contractId: string;
    userId: string;
    declinedAt: string; // ISO 8601
  };
}
```

#### `exitedSdk` Payload

Emitted when the person closes the flow (the close control in `overlay` mode), closes the QR screen, and after `atdpDeclined`. `data` is the backend response when the person closes after a successful result, and `null` otherwise.

```typescript
{
  action: 'exitedSdk';
  payload: {
    data: unknown | null;
  };
}
```

#### `ocr` Payload

Emitted once, after the verification API accepts the OCR request (HTTP 200). It is not emitted after recognition alone, and it is not emitted when the API returns any other status or the request fails. `document` omits fields the recognizer did not return. `mrz` and `barcode` are omitted when that source was not read. `fullName` is `firstName` and `lastName` joined with a space, and it is not part of the request sent to the API. Dates are `YYYY-MM-DD` only when the day, month, and year were all read from the document. `mrz.verified` is the MRZ check-digit result, not an identity verification. Images are base64 JPEG strings without a `data:` prefix, or `null`.

```typescript
{
  action: 'ocr';
  payload: {
    flow: 'ocr';
    contractId: string;
    userId: string;
    document: {
      documentNumber?: string;
      firstName?: string;
      lastName?: string;
      fullName?: string;
      personalIdNumber?: string;
      placeOfBirth?: string;
      issuingAuthority?: string;
      dateOfBirth?: string;
      dateOfIssue?: string;
      dateOfExpiry?: string;
      country?: string;
      countryCode?: string;
      sex?: string;
      address?: string;
      maritalStatus?: string;
      nationality?: string;
      documentType?: string;
      mrz?: Record<string, string | boolean>;
      barcode?: {
        barcodeType?: string;
        parsed?: boolean;
        uncertain?: boolean;
        stringData?: string;
        fields?: Record<string, string>;
      };
    };
    images: {
      frontImage: string | null;
      backImage: string | null;
      faceImage: string | null;
    };
  };
}
```

`faceImage` is the portrait printed on the document.

#### `userFinished` Payload

Emitted when the person closes the result screen, after `result` or `ocr`, or closes the final error screen, after `become-kyc:error` with `RESULT_FAILED`. When your contract closes the result screen automatically, it is emitted without a click. If `redirect-url` is set, the browser opens it right after this event. `userFinished` alone does not mean success: check whether `result` or `ocr` came before it. After OCR, `data` is `null`. The document and images stay on the earlier `ocr` event.

```typescript
{
  action: 'userFinished';
  payload: {
    flow: 'onboarding' | 'reverification' | 'ocr';
    userId?: string;
    contractId: string;
    data: unknown; // Verification response, or null after OCR and after a final error
    executionMode: 'local' | 'qr';
  };
}
```
`executionMode` is where the flow ran. `local`: on this device, including after the person chose **Continuar en este dispositivo** on the QR screen. `qr`: on the phone that scanned the QR code. Ignoring it keeps the event as before.

---

### `become-kyc:error`

Emitted for fatal or blocking errors. Dispatched as a separate `CustomEvent` (not inside `become-kyc:event`).

```typescript
{
  code: string | number;
  message?: string;
  status?: number;
  retryable?: boolean;
  data?: unknown;
  flow?: string;
}
```

#### Error codes

- `CONFIG_FETCH_FAILED` — Startup failed. This includes a private-config HTTP failure and a rejected startup check (missing `contractId`, missing or malformed `accessToken`, or missing `userId` for reverification). `message` is the diagnostic (`HTTP 401`, `Missing contractId`, `Missing accessToken`, `Invalid or malformed accessToken`, `Request timeout`, and so on). `status` is the HTTP status when the failure was an HTTP response. `retryable` is true for timeouts, network failures, HTTP 429, and HTTP 5xx.
- `USER_ALREADY_EXISTS` — Onboarding with a `userId` your company already has an active identity for. The flow does not start. `retryable` is false.
- `USER_NOT_FOUND` — Reverification with a `userId` your company has no active identity for. The flow does not start. `retryable` is false.
- `FLOW_UNAVAILABLE` — The contract disables a step the requested flow needs to finish: `reverification` without liveness, or a flow that requires the document photo with capture disabled. Checked at startup, before the person does anything; the flow does not start. The person sees that the process is not available; `message` names the flow and the step. `retryable` is false. Contract settings are managed by Become: ask support to enable the step for your contract.
- `KYC_BLOCKED` — Onboarding on a contract that checks whether the user may start, and the check refused this `userId` for now (for example, after too many failed attempts). The flow does not start. The person sees why and, when the restriction has an end, from when they can try again. `retryable` is false. On those contracts `userId` is required, and the company is read from your access token; without either, startup fails with `CONFIG_FETCH_FAILED`. If the check cannot be completed (the service is unreachable, rejects the token, or answers unexpectedly), startup also fails with `CONFIG_FETCH_FAILED` and the flow never starts without a decision. A rejected token (`status` 401 or 403) is not retried: issue a new token.
- `PUBLIC_CONFIG_FETCH_FAILED` — Public config fetch failed
- `FRAME_UNAVAILABLE` — The verification frame did not start within 15 seconds, usually because your page's `Content-Security-Policy` does not allow `https://websdk.svi.becomedigital.net` in `frame-src`, or the network blocked it. `retryable` is true. See [Troubleshooting](troubleshooting.md#common-issues).
- `CONTAINER_TOO_SMALL` — The element is smaller than the flow can be shown in. The event also carries `size`, `minimum` and `recommended`, each `{ width, height }` in pixels. It is emitted once each time the element becomes too small, and the flow resumes by itself when it is large enough. See [Layout](web-sdk.md#layout).
- `401` — The verification submission was not authorized (HTTP 401). The API validates the access token at this stage, so an expired or invalid token is reported here. This does not by itself mean the end user typed a wrong credential. `data` is the response body when the transport provided one. See [Token validation and security](integration-guide.md#token-validation-and-security).
- `RESULT_FAILED` — The flow ended on an error. Emitted when the person closes the final error screen, right before `userFinished`.
- `QR_SESSION_INVALID` — The QR attempt service refused the access token. `status` 401: the request carried no valid Bearer token. `status` 403: the token is invalid, expired, or issued for another environment (check that `environment` matches the token). Not retried. See [QR verification](#qr-verification).
- `QR_EXPIRED` — The QR code expired before the verification finished, or no longer exists (`status` 404).
- `QR_FAILED` — The verification on the phone failed. `failureReason` is the reason the phone reported; `retryable` says whether a new attempt can succeed.
- `QR_CANCELLED` — The QR attempt was cancelled. `retryable` is true when the person invalidated the code on the computer: a new code can be generated.
- `QR_STATUS_UNAVAILABLE` — The desktop could not confirm how the phone's verification ended, and the person chose to cancel. It does not mean the verification failed: retrieve the results with the API.
- `QR_CREATE_FAILED` — The QR code could not be created. `retryable` is true when the service was unavailable.

The end-user sentence is not this payload. `<become-kyc-sdk>` shows the catalog sentence (`errors.startup`). HTTP 401 and HTTP 403 use the authorization sentence. The status number and response body stay on this event. Override the sentence with `setConfig({ texts })` before the element starts.

---

### `become-kyc:warning`

Emitted for non-critical initialization warnings.

```typescript
{
  warnings: string[];
}
```

---

## QR verification

QR verification lets a person who opens the verification on a computer complete it on their phone. It is optional and off unless your contract enables it. It is useful when people start on a computer that may have no camera, or a worse one than their phone's.

**Enabling it.** QR is a contract setting managed by Become; no attribute or `setConfig()` value turns it on or off. Ask support to enable it for your contract. Your integration stays the same: `<become-kyc-sdk>`, `<become-button>`, and the hosted page show the code when the contract has it on.

**Who sees the code.** A computer, a device with a mouse or trackpad, shows a QR code instead of starting the verification. A phone or tablet that opens the same page runs the verification directly, without a code.

**Moving to the phone.** The person scans the code with the phone's camera. The phone opens the hosted page with the values of your integration (`contract-id`, `access-token`, `user-id`, `flow`, `locale`, `country`, `doc-type`, `redirect-url`, and the rest, except `customer-id`: see the limitations below) and runs the verification there. When the phone finishes, it tells the person to return to their computer (text `result.qr.successMessage`) and opens `redirect-url` if you set one. Meanwhile, the computer waits and reports how the phone's verification ended.

QR is available for `onboarding` only: its results reach you by webhook or the API, not through the phone's events. `reverification` and `ocr` deliver their result on events of the device that ran them, so they always start on the device that opened them, without a code.

By default the computer also offers **Continuar en este dispositivo**, so the person can verify on the computer instead. The contract can turn it off: the computer then shows only the code, and the verification never starts there.

Each code is one attempt. The phone that opens it first keeps it: a reload on that phone continues the same verification. Another device that opens the same code sees that it was already opened on another device. A code that ended cannot be opened again.

Under the code, two icon buttons help: one shows the code larger (**Ampliar código QR**), the other copies the link the code contains (**Copiar enlace**), for example to open it on the phone another way. That link carries the access token, like the code.

What the computer shows and emits:

| Phone | Computer | Event |
|-------|----------|-------|
| Not opened yet | The code | – |
| Opened, verifying | A waiting screen; the code is gone | – |
| Finished | The result success screen, as after a local verification | `become-kyc:event` `result` (`become:result`), then, when the person presses the finish button (or `result.autoClose` closes it), `userFinished` with `executionMode: 'qr'` (`become:userFinishedSdk`). Then `redirect-url`, if set, and the element removes itself |
| Failed | An end screen | `become-kyc:error` `QR_FAILED` |
| Code expired | An end screen | `become-kyc:error` `QR_EXPIRED` |
| Code cancelled | An end screen | `become-kyc:error` `QR_CANCELLED` |
| Code invalidated on the computer | An end screen | `become-kyc:error` `QR_CANCELLED` with `retryable: true` |
| Token refused | An end screen | `become-kyc:error` `QR_SESSION_INVALID` |

Each outcome is emitted once per code, as soon as the computer learns it. Closing an end screen emits `exitedSdk`.

**New code.** After `QR_EXPIRED`, `QR_CANCELLED`, or a `QR_FAILED` with `retryable: true`, the end screen offers **Generar nuevo código**. A new code is a new attempt with its own outcome; an ended code is never reused. The same element can therefore emit a `QR_*` error and later `result` and `userFinished` for the next code. Treat a `QR_*` error as the end of that code. The session ends with `userFinished` or `exitedSdk`.

**Invalidar código.** When a code has stayed unopened for the time your contract sets (5 minutes by default), the computer offers **Invalidar código**. It checks the code first. If nobody opened it, the code is cancelled and the computer emits `QR_CANCELLED` with `retryable: true`. If a phone opened it meanwhile, nothing is cancelled and the computer shows the waiting screen. The computer never cancels a code a phone has opened.

The completion is the same as after a local onboarding: `result` and `userFinished` carry the same fields, and their `data` is the `newIdentity` response (`code`, `message`, `url_resource`, `user_id`) for the identity the phone created or used. Only `executionMode` tells them apart. Then wait for the [webhook](integration-guide.md#webhook-notification) or [retrieve the transaction results](integration-guide.md#retrieve-the-transaction-results) with that `userId`.

The computer checks the code every few seconds. When the service does not answer after several retries, the person sees **Volver a consultar** and **Cancelar**. Volver a consultar checks the same code again. Cancelar ends the code and emits the outcome it could confirm (`QR_CANCELLED`, `QR_FAILED`, or `userFinished` if the phone had finished), else `QR_STATUS_UNAVAILABLE`, then `exitedSdk`.

When the contract allows it, **Continuar en este dispositivo** is offered. Choosing it checks the computer's camera first. Without a camera, or without permission, the person sees what to do, **Reintentar**, and **Volver al código QR**; the code stays valid meanwhile and the same code is shown again. Once a camera works, the code is cancelled so the phone can no longer use it, and the verification starts on the computer. A phone that already opened the code keeps it: the computer then shows the waiting screen instead.

While a code is live, reloading or closing the page asks for confirmation, when the browser allows it. A reload is not a cancellation: with the same attributes, the same code is shown again while it can still be used, or a new one when it ended. Closing the SDK (its close control, or removing the element) cancels a code nobody opened yet, as far as the browser lets the request go out. Closing the tab does not: that code stays valid until the service expires it.

**Limitations.** The computer and the phone do not talk to each other. Closing the computer's page, or its waiting screen giving up, does not stop a verification that already started on the phone; that verification can still finish and reach your webhook. How long a code stays valid is decided by the service, not by the SDK. That only one device uses a code is enforced by the service; the checks in the browser alone do not guarantee it. The phone does not receive `customer-id`, so a verification completed through the code is submitted without it. The computer is recognized by its pointer, not its screen size: a computer with only a touch screen runs the verification directly.

The phone uses the same access token, so it must stay valid until the phone submits the verification, and it must be issued for the environment the SDK runs in.

`userId` is the onboarding's identity, including the one the backend created when you passed no `user-id`.
## Become Button events

These events are emitted by the `<become-button>` element itself. They have different names and payloads from the KYC Web Component events.

| Event | When |
|-------|------|
| `become:ready` | SDK mounted successfully |
| `become:result` | The API accepted the verification submission |
| `become:ocr` | The verification API accepted the OCR request (HTTP 200). Same payload as `ocr` on `<become-kyc-sdk>` |
| `become:userFinishedSdk` | The person closed the result screen, after success or a final error |
| `become:exitedSdk` | User closed the SDK |
| `become:errorSdk` | Fatal or token errors |
| `become:stepLifecycleEvent` | A step started, finished, was retried, or failed |
| `become:documentCaptured` | One document side was captured |
| `become:livenessResult` | One liveness validation attempt finished |

### `become:ready` Payload

The `become-kyc:ready` payload of `<become-kyc-sdk>`. It is emitted each time the flow opens, after the SDK has resolved configuration and mounted.

```typescript
{
  version: string;
  contractId: string;
  flow: 'onboarding' | 'reverification' | 'ocr';
}
```

### `become:result` Payload

The `result` payload of `<become-kyc-sdk>`. `data` is the response to the verification submission, not the transaction result.

```typescript
{
  flow: 'onboarding' | 'reverification';
  userId: string;
  contractId: string;
  data: unknown; // Response to the verification submission
}
```

### `become:userFinishedSdk` Payload

`data` is the response from `become:result`, or `null` when there was none. After OCR it is `null` even when `become:ocr` already delivered the document.

```typescript
{
  flow: 'onboarding' | 'reverification' | 'ocr';
  data: unknown;
  userId?: string; // As on userFinished
  executionMode: 'local' | 'qr'; // As on userFinished
}
```

### `become:exitedSdk` Payload

The `exitedSdk` payload of `<become-kyc-sdk>`.

```typescript
{
  data: unknown | null;
}
```

### `become:stepLifecycleEvent` Payload

The `stepLifecycleEvent` payload of `<become-kyc-sdk>`. The steps and status values are the same: see [`stepLifecycleEvent` Payload](#steplifecycleevent-payload).

```typescript
{
  step: string;
  userId?: string;
  contractId: string;
  status: 'initiated' | 'completed' | 'retried' | 'error';
  timestamp?: string; // ISO 8601
}
```

### `become:documentCaptured` Payload

The `documentCaptured` payload of `<become-kyc-sdk>`.

```typescript
{
  side: 'front' | 'back';
  userId?: string;
  contractId: string;
  timestamp: string; // ISO 8601
}
```

### `become:livenessResult` Payload

The `livenessResult` payload of `<become-kyc-sdk>`.

```typescript
{
  status: 'success' | 'failed';
  livenessType: 'active' | 'active-redirect';
  userId?: string;
  contractId: string;
  timestamp: string; // ISO 8601
}
```

### `become:errorSdk` Payload

```typescript
{
  code: string | number;
  message?: string;
  status?: number;
  retryable?: boolean;
  data?: unknown;
  flow?: string;
}
```

Startup failures include `code` (`CONFIG_FETCH_FAILED` or `FRAME_UNAVAILABLE`), the diagnostic `message`, `status` when the failure was HTTP, and `retryable`. The button does not paint a second message for an error that happens after the SDK has opened.

---

## Listening to Events

### `<become-kyc-sdk>`

Use these listeners on the page that contains the custom element. They do not apply to the hosted verification URL.

```javascript
// All business logic events
document.addEventListener('become-kyc:event', (event) => {
  const { action, payload } = event.detail;
  
  switch (action) {
    case 'stepLifecycleEvent':
      console.log('Step:', payload.step, 'Status:', payload.status);
      break;
    case 'result':
      console.log('Verification submitted:', payload.flow);
      break;
    case 'atdpDeclined':
      console.log('User declined ATDP');
      break;
    case 'exitedSdk':
      console.log('User exited SDK');
      break;
    case 'userFinished':
      console.log('User finished:', payload.flow);
      break;
    case 'stepChange':
      console.log('Step changed to:', event.detail.stepId);
      break;
  }
});

// Errors
document.addEventListener('become-kyc:error', (event) => {
  console.error('SDK error:', event.detail);
});

// Ready
document.addEventListener('become-kyc:ready', (event) => {
  console.log('SDK ready:', event.detail);
});

// Warnings
document.addEventListener('become-kyc:warning', (event) => {
  console.warn('SDK warnings:', event.detail.warnings);
});
```

### Become Button

```javascript
const button = document.querySelector('become-button');

button.addEventListener('become:result', (event) => {
  console.log('Verification submitted:', event.detail.flow);
});

button.addEventListener('become:errorSdk', (event) => {
  console.error('Verification error:', event.detail);
});

button.addEventListener('become:userFinishedSdk', (event) => {
  console.log('User finished:', event.detail);
});

button.addEventListener('become:exitedSdk', (event) => {
  console.log('User exited:', event.detail);
});
```

---

## Event Flow Summary

These sequences are for `<become-kyc-sdk>`. The button uses the `become:*` names in the table above. The hosted page does not expose this sequence to your application.

### Successful Onboarding Flow

1. `become-kyc:ready` — SDK mounted
2. `become-kyc:event` (stepLifecycleEvent: `intro`, `initiated`)
3. `become-kyc:event` (stepLifecycleEvent: `intro`, `completed`)
4. `become-kyc:event` (stepLifecycleEvent: `atdp`, `initiated`)
5. `become-kyc:event` (stepLifecycleEvent: `atdp`, `completed`)
6. `become-kyc:event` (stepLifecycleEvent: `contactValidation`, `initiated`)
7. `become-kyc:event` (stepLifecycleEvent: `contactValidation`, `completed`)
8. `become-kyc:event` (stepLifecycleEvent: `documentType`, `initiated`)
9. `become-kyc:event` (stepLifecycleEvent: `documentType`, `completed`)
10. `become-kyc:event` (stepLifecycleEvent: `countrySelection`, `initiated`)
11. `become-kyc:event` (stepLifecycleEvent: `countrySelection`, `completed`)
12. `become-kyc:event` (stepLifecycleEvent: `capture`, `initiated`)
13. `become-kyc:event` (stepLifecycleEvent: `capture`, `completed`)
14. `become-kyc:event` (stepLifecycleEvent: `liveness`, `initiated`)
15. `become-kyc:event` (stepLifecycleEvent: `liveness`, `completed`)
16. `become-kyc:event` (stepLifecycleEvent: `result`, `initiated`)
17. `become-kyc:event` (stepLifecycleEvent: `result`, `completed`)
18. `become-kyc:event` (action: `result`, payload with flow data)
19. `become-kyc:event` (action: `userFinished`)

### User Exits Early

1. `become-kyc:event` (action: `exitedSdk`)
2. Component removes itself from DOM

### User Declines ATDP

1. `become-kyc:event` (action: `atdpDeclined`)
2. `become-kyc:event` (action: `exitedSdk`)
3. Component removes itself from DOM

### Token Rejected / Final Error

1. `become-kyc:error` (code: `401`) — only when the API rejected the token at submission
2. The person closes the error screen
3. `become-kyc:error` (code: `RESULT_FAILED`)
4. `become-kyc:event` (action: `userFinished`)
5. Browser opens `redirect-url`, if set. Component removes itself from DOM

---

## Distinguishing Submission, Cancellation, and Failure

These outcomes describe how the SDK ended, not the transaction result. After any of them the SDK's responsibility is complete. Retrieve the transaction results with the API: [Retrieve the transaction results](integration-guide.md#retrieve-the-transaction-results).

| Outcome | Events |
|---------|--------|
| **Submitted** | `become-kyc:event` with `action: 'result'` → `action: 'userFinished'` |
| **User cancelled** | `become-kyc:event` with `action: 'exitedSdk'` |
| **ATDP declined** | `become-kyc:event` with `action: 'atdpDeclined'`, then `action: 'exitedSdk'` |
| **Final error** | `become-kyc:error` with `code: 'RESULT_FAILED'` → `become-kyc:event` with `action: 'userFinished'` |
| **QR verification** | `result` → `userFinished` when the phone finished, as above, or `become-kyc:error` with a `QR_*` code. See [QR verification](#qr-verification) |
| **Startup failure** | `become-kyc:error` with `code: 'CONFIG_FETCH_FAILED'` (check `retryable`) |

A declined ATDP also ends with `exitedSdk`, so check for `atdpDeclined` before treating `exitedSdk` as a cancellation. A final error also ends with `userFinished`, so check for `result` before treating `userFinished` as a submitted verification.

For the Become Button, check `become:result` (submitted), `become:userFinishedSdk` (finished, after a submission or a final error), `become:exitedSdk` (cancelled or declined), `become:errorSdk` (error).

For what the person sees when startup fails, see [Troubleshooting](troubleshooting.md).