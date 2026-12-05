# Repository agent guidance

Follow existing repository documentation, approved scope, security and release controls. This guidance supplements those requirements and does not grant additional authority.

## Application performance engineering (apply when relevant)

During approved development, consider the following techniques where relevant to the changed component and actual user needs. This is guidance, not a mandatory implementation checklist or a new release gate.

- UX: skeleton/progressive loading, streamed AI responses, safe optimistic updates, long-list virtualization, and avoiding unnecessary re-renders.
- APIs and execution: deduplicate requests, debounce search/autocomplete, paginate results, move slow work to existing background processing, bound external-call timeouts, and parallelize independent calls safely.
- Data: eliminate N+1 queries, cache frequently accessed data with authorization/freshness safeguards, index common queries, select required columns only, and use appropriate connection pooling.
- Frontend/assets: WebP/AVIF, Brotli/Gzip, remove unused dependencies, lazy-load offscreen images, server/build-time rendering where suitable, defer third-party scripts, split JavaScript by page, browser-cache static assets, and self-host fonts with limited weights where appropriate.
- Infrastructure: consider CDN, application/database proximity and load balancing only when measured demand warrants them.
- Evidence: use existing tracing (including OpenTelemetry where available), real-user performance monitoring and slow-device/network tests where applicable; compare relevant before/after latency, throughput or resource consumption when optimizing.

Prefer the smallest sufficient change and existing capabilities. Do not add Redis, a queue, CDN, replicas, telemetry stack or other infrastructure merely to satisfy this list. Never compromise correctness, financial semantics, security, isolation, authorization, approval controls or data consistency for speed. Do not expand approved scope: report unrelated bottlenecks separately. Existing repository governance and release rules remain authoritative. No blanket retrofit or extra approval process is required.
