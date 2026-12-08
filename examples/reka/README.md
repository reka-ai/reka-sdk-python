# Reka: publish each model's facts in its /v1/models listing

- Upstream spec: Reka API docs https://docs.reka.ai/chat/api-reference/list-models
  (`GET https://api.reka.ai/v1/models` already returns `context_length`,
  `max_output_length`, modalities and pricing per model — the docs' own
  example is reka-edge-2603 at 16384).
- Deliverables: `client/check.ts` (reference client, bun/node) and `server/`
  (a listing item whose `describedby` carries a model-layer facts document in
  the published shape, contract H4; limits follow the docs' example).
- Integration point (host side): the `/v1/models` response builder — one
  descriptor per item from the route's own facts (H1-H5); client precedence
  is C4.
- Verification: `bun client/check.ts server/listing.json reka-edge-2603` prints
  `{"model":"reka-edge-2603","layer":"model","context":16384,"output":16384}`
  with digest and size verified.
