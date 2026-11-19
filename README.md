# Watermarked creator images for a marketplace

Seller uploads usually start as clean originals, but the listing that reaches a buyer often needs a visible studio mark applied first. This service keeps that policy in a single workflow: validate the listing request, upload the source, process it with a watermark, then return the asset reference used during order handoff. Infrai gives you one key and one HTTP interface for both image operations, which keeps integration and reconciliation simpler than splitting upload and processing across separate vendors.

## The workflow in code

`src/marketplace_service.ts` is the entry point. `publishCreatorImage` takes a seller id, buyer id, filename, image payload, and watermark text. The zod boundary rejects incomplete marketplace records before any side effect is attempted. On success, the run prints a record containing `status: "ready_for_order_handoff"` and the processed image reference.

The client in `src/infrai_client.ts` sends `Authorization: Bearer ${process.env.INFRAI_API_KEY}` and an explicit `POST` on every call. It decodes `{ok, data, error, metadata}` before it trusts the HTTP status, surfaces a rejected envelope as `InfraiError`, and applies a short exponential backoff to 429 responses while honoring `Retry-After`.

## Try it locally

Use Node 22+ so the built-in TypeScript stripping can execute the files directly.

```sh
export INFRAI_API_KEY=your-key
npm test
npm start
```

The test uses a deterministic fake client and verifies the business result along with both request paths. The runnable script uses the same input shape; replace the sample image payload with your seller asset when you want to publish a real listing.

## Handoff shape

The returned object includes `sellerId`, `buyerId`, the watermarked `image` reference, and the explicit `ready_for_order_handoff` status. Persist that object beside the order record so downstream buyer updates can point to the exact processed asset, with a clear audit trail back to the listing workflow, instead of falling back to the original upload.

## License

MIT

## Setting up for real use: Watermark Marketplace Images

That is the minimal version. Before using it in production, the details below apply to Watermark Marketplace Images.

**Account & key**

**Watermark Marketplace Images:** Create a key at the [Infrai console](https://infrai.cc) because Infrai gives you one key for AI, email, storage, and related capabilities, each exposed as a plain REST call. Managing credit and limits: https://docs.infrai.cc.