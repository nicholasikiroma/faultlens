# `@faultlens/sdk`

Zero-dependency Node.js `FlightRecorder` and webhook capture SDK for [FaultLens](https://github.com/faultlens/faultlens).

- **Node.js >= 20** (ESM)
- **Zero third-party runtime dependencies** (uses built-in `node:http`, `node:crypto`, `node:async_hooks`, and `node:diagnostics_channel`)
- **Non-blocking & bounded delivery** (`maxInFlight`, per-delivery `timeoutMs`, redirect refusal, and `safeTry` isolation)

## Installation

```sh
npm install @faultlens/sdk
```

## Quickstart (Express + Webhook Capture)

```ts
import express from 'express';
import { createFaultLensClient } from '@faultlens/sdk';

const faultlens = createFaultLensClient({
  baseUrl: process.env.FAULTLENS_API_URL ?? 'http://127.0.0.1:3000',
  apiKey: process.env.FAULTLENS_INGEST_KEY!,
  timeoutMs: 1000,
  maxInFlight: 8,
  webhooks: {
    signingSecret: process.env.FAULTLENS_SIGNING_SECRET!,
  },
});

const app = express();

// 1. Attach FlightRecorder middleware to capture socket aborts, exceptions, and downstream spans
app.use(faultlens.middleware.express());

// 2. Capture inbound webhook payloads asynchronously without blocking the HTTP response
app.post('/webhooks/orders', express.raw({ type: 'application/json' }), (req, res) => {
  void faultlens.webhooks.capture(req.body);
  res.status(202).json({ accepted: true });
});

app.use(faultlens.middleware.expressError());
```

## Framework Adapters

Built-in adapters are exposed on `faultlens.middleware` and also exported from `@faultlens/sdk/adapters`:

- **Node `http`**: `faultlens.middleware.nodeHttp(handler, { routeTemplate })` (`withFlightRecorderNodeHttp`)
- **Express**: `faultlens.middleware.express()` and `faultlens.middleware.expressError()` (`flightRecorderExpressMiddleware`, `flightRecorderExpressErrorObserver`)
- **Fastify**: `faultlens.middleware.fastify(fastify)` (`registerFlightRecorderFastify`)
- **Hono (`@hono/node-server`)**: `faultlens.middleware.hono()` (`flightRecorderHonoMiddleware`)
- **NestJS**: `faultlens.middleware.nestMiddleware()` and `faultlens.middleware.nestInterceptor(rxjs)` (`createFlightRecorderNestMiddleware`, `createFlightRecorderRxjsInterceptor`)

## Delivery Guarantees

- `webhooks.capture(rawBody)` snapshots the `Uint8Array`, computes the `x-faultlens-signature` HMAC-SHA256 header, enforces `MAX_INGEST_BODY_BYTES` (1 MiB), and returns a `DeliveryResult` without throwing.
- `FlightRecorder` seals runtime episodes (`Episode`) on response finish or socket abort, strips raw `capturedBytes`, and ships failure episodes to `POST /v1/ingest/episodes` without blocking host responses.

## License

Licensed under the Apache License 2.0.
