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
  };
}
```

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
| **Startup failure** | `become-kyc:error` with `code: 'CONFIG_FETCH_FAILED'` (check `retryable`) |

A declined ATDP also ends with `exitedSdk`, so check for `atdpDeclined` before treating `exitedSdk` as a cancellation. A final error also ends with `userFinished`, so check for `result` before treating `userFinished` as a submitted verification.

For the Become Button, check `become:result` (submitted), `become:userFinishedSdk` (finished, after a submission or a final error), `become:exitedSdk` (cancelled or declined), `become:errorSdk` (error).

For what the person sees when startup fails, see [Troubleshooting](troubleshooting.md).