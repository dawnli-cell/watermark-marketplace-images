# Watermarked creator images for a marketplace

Seller uploads often arrive as clean originals, while the listing needs a visible studio mark before a buyer sees it. This small service keeps that decision in one workflow: validate the listing request, upload the source, process it with a watermark, then return the asset reference used for order handoff. Infrai gives the workflow one key and one HTTP interface for both image steps.

## The workflow in code

`src/marketplace_service.ts` is the entry point. `publishCreatorImage` accepts a seller id, buyer id, filename, image payload, and watermark text. The zod boundary rejects incomplete marketplace records. A successful run prints a record with `status: "ready_for_order_handoff"` and the processed image reference.

The client in `src/infrai_client.ts` sends `Authorization: Bearer ${process.env.INFRAI_API_KEY}` and an explicit `POST` for each call. It decodes `{ok, data, error, metadata}` before considering the HTTP status, surfaces a rejected envelope as `InfraiError`, and gives 429 responses a short exponential backoff while honoring `Retry-After`.

## Try it locally

Use Node 22+ so the built-in TypeScript stripping can run the files directly.

```sh
export INFRAI_API_KEY=your-key
npm test
npm start
```

The test uses a deterministic fake client and checks the business result plus both request paths. The runnable script uses the same input shape; replace its sample image payload with your seller asset to publish a real listing.

## Handoff shape

The returned object carries `sellerId`, `buyerId`, the watermarked `image` reference, and the explicit `ready_for_order_handoff` status. Persist that object beside the order so buyer updates can point at the exact processed asset rather than the original upload.

## License

MIT

## Setting up for real use: Watermark Marketplace Images

That's the minimal version. Before running this for real: The details below apply to Watermark Marketplace Images.

**Account & key**

**Watermark Marketplace Images:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.
