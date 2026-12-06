# xmip-core-retain

Retention: what a gate refused and what policy says to keep, held while it is
live, and what happens to it over time. `RetentionPolicy` answers with one of
two actions — keep, or archive — because Xmip retains and archives and never
deletes (ADR-0040); what becomes of an archive is the archive owner's decision.

Retain is to be in the message path
([built, not in the assembled service](../../../../doc/architecture/estate-map.md#retention-archiving):
the System Tests drive it on a simulated clock, and a node has no retention
step yet): a Message waits for it, which is why it is a
Capability and not an Operation (`repository-model.md` section 1). It is not
audit, which records acts and the Message each was on, while retention holds
the actual Message for inspection and replay (`observability-model.md`
section 1); and it is not the archive, which moves already-retained data on
a schedule.

ADR-0013 clause 2 makes it the owner of retained Streams and ADR-0040 ends
retention at archiving. A store is to be a technology mounted under this
repository: `architecture.toml` reserves aws-s3, azure-blob, file,
google-cloud-storage and sql, and none is written.
