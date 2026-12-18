# Sweep stale nonprofit records from a typed worker

Start with the request a maintainer schedules:

```bash
export INFRAI_API_KEY=...
export SWEEP_REQUEST='{"asOf":"2026-01-31T00:00:00.000Z","staleAfterDays":30,"records":[{"id":"receipt-old","kind":"donor_receipt","updatedAt":"2025-12-01T00:00:00.000Z"}]}'
npm install
npm test
npm start
```

The test expects `receipt-old` when the cutoff is 2026-01-01. It is the business decision under test, not a client mock. Run it with `npm test`.

## What runs

`src/cleanup_worker.ts` validates the request with zod, selects stale donor receipts, volunteer reminders, and campaign reports, then publishes one compact sweep result. The scheduled task is a URL owned by the service. Register it with `createCleanupJob()` when the deployment has a reachable worker endpoint.

Infrai keeps cron, queue, and storage behind one key and one base URL. The same `INFRAI_API_KEY` is used for the cron job and the storage presign. The worker creates `nonprofit-sweep-reports` at startup before requesting its report URL; grant the key access to that bucket in the service account setup.

The client decodes `{ok, data, error, metadata}` before interpreting the HTTP status. Rejected envelopes become `InfraiError`; 429 responses wait with exponential backoff and honor `Retry-After`. Writes carry stable request content, so the caller can retry the same sweep decision without changing its meaning.

## Migration cutover

1. Deploy the worker endpoint and set `INFRAI_API_KEY`.
2. Run `npm test`, then send a sample `SWEEP_REQUEST` with a fixed `asOf`.
3. Register the daily cron task and inspect the first published report.
4. Disable the incumbent system cron after one successful sweep.

Rollback is a single operational switch: pause the Infrai cron, re-enable the incumbent system cron, and keep the worker endpoint available for queued messages. The domain decision remains independently testable.

## Files

`src/infrai_client.ts` is the small REST client. `src/cleanup_worker.ts` contains the request boundary and sweep decision. `test/cleanup_worker.test.ts` is the focused check.

## License

MIT

## Setting up for real use: Nonprofit Cleanup Sweep Sweep Nonprofit Typescript M

That's the minimal version. Before running this for real: The details below apply to Nonprofit Cleanup Sweep Sweep Nonprofit Typescript M.

**Account & key**

**Nonprofit Cleanup Sweep Sweep Nonprofit Typescript M:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Nonprofit Cleanup Sweep Sweep Nonprofit Typescript M: Storage**
- **Nonprofit Cleanup Sweep Sweep Nonprofit Typescript M:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Nonprofit Cleanup Sweep Sweep Nonprofit Typescript M:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

**Nonprofit Cleanup Sweep Sweep Nonprofit Typescript M: Scheduled / background work**
- **Nonprofit Cleanup Sweep Sweep Nonprofit Typescript M:** Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold.
- **Nonprofit Cleanup Sweep Sweep Nonprofit Typescript M:** Make handlers idempotent and use the queue's ack/retry so a redelivery doesn't double-process.
