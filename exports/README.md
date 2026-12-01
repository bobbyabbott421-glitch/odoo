# CRM session export

[Read the transcript](transcript.md) or open the [conversation records](records/conversation.jsonl), [tool index](records/tool-records.jsonl) and [selected tool exchanges](records/selected-tool-exchanges.jsonl). The transcript identifies gaps in the recoverable session history.

The original ZIP contains 745 entries and is 258,114,847 bytes. It is stored in six parts so each fits within GitHub’s per-file limit. To reconstruct and verify the original ZIP from the repository root, run

```sh
cd exports/archive
cat crm-session-export.zip.part-00[1-6] > crm-session-export.zip
sha256sum -c SHA256SUMS
```

The ZIP includes its own contents guide and per-file SHA-256 manifest.
