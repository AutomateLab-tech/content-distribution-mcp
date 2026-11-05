# Recover a failed distribution without duplicate posts

Read `channel_hints` for the chosen channel and configure credentials locally. Use a stable content ID and original canonical URL. Retrying the same content on the same channel should use the same ID; generating a new ID can create a duplicate.

Check `post_status` with `content_id` and, where needed, `channel`. Distinguish a queued item, a failed delivery and a published item with a public receipt. Reconcile an unknown remote outcome before repeating a publish request.

Use `post_schedule` to queue an already-finished payload. A scheduler still needs to invoke `post_drain` after the due time. Inspect the result and public URL after draining. A queue timestamp alone does not show that a platform accepted the post.

Test retry and scheduling with fake adapters or a supported dry run. Never create real test posts on a user's accounts. Keep notification or platform-policy failures visible; do not mark a failed channel as delivered because another channel succeeded.
