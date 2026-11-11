---
name: kombu-pubsub-update-mask-workaround
description: Temporary patch over a kombu 5.7.0 Pub/Sub bug in memoryful-backend — how to tell when upstream fixed it and how to remove the patch
metadata:
  type: project
---

`memoryful-backend/app/core/pubsub.py` is a workaround for a kombu bug, meant to be deleted
once kombu fixes it. Added 2026-11-11 against kombu 5.7.0 (released 2026-11-03).

**The bug.** In `kombu/transport/gcpubsub.py`, `_create_subscription` updates a subscription
that already exists with an update mask Pub/Sub rejects: it appends the immutable `filter`
field, and it lists the nested path `expiration_policy.ttl`. One bad path fails the whole
update, so no setting ever reaches an existing subscription. The worker only logs
`failed to update subscription` and carries on. Introduced by celery/kombu#2532; no upstream
issue existed when the patch was written, and none was filed by us.

**Why:** nothing fails when upstream fixes this. `app/tests/test_pubsub.py` checks only our
own mask repair and that Celery resolves `app.core.pubsub:Transport`, so the patch would sit
there as a no-op forever unless someone looks.

**How to apply:** when kombu is upgraded, or when touching Celery config, check whether the
fix landed:

```bash
docker exec memoryful-celery-local python -c "import inspect, kombu, kombu.transport.gcpubsub as g; s = inspect.getsource(g); print(kombu.__version__, 'expiration_policy.ttl' in s, 'paths.append(\"filter\")' in s)"
```

Both `False` means fixed. Then remove the patch: delete `app/core/pubsub.py` and
`app/tests/test_pubsub.py`, and drop the two `broker_transport` lines from
`app/core/celery_app.py`. If only one is `False`, trim `FilterlessSubscriber` to the part
still needed. Confirm afterwards with the production-analyzer that the worker logs
`subscription updated` and no `failed to update subscription` on start.

The local Pub/Sub emulator cannot update `expiration_policy` at all, so the local worker
warns on every start with or without the patch. Only production shows a clean update.
