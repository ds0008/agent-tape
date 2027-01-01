# Explicit runtime ports (v0.4.0 SDK)

These helpers ship in published v0.4.0. They wrap existing I/O and do not own an agent loop, install provider SDKs, or create a sandbox.

## Independent parallel work

`parallelCalls(session, kind, groupName, tasks, concurrency = 8)` executes independent tasks within one recorded boundary. Each task has `{name, input, run}`. Inputs record the ordered descriptors and concurrency; output is an ordered array of success/error envelopes. All workers settle, including failures, before the group completes. Limits are 1–64 workers and at most 10000 tasks. Frozen replay executes no task callbacks.

```js
const outcomes = await parallelCalls(
  session,
  'tool',
  'read-group',
  [
    { name: 'read', input: { path: 'a' }, run: readFilePort },
    { name: 'read', input: { path: 'b' }, run: readFilePort },
  ],
  2,
);
```

Separate model and tool groups so partial replay can run model groups live while freezing tools. Tasks must be independent and must not nest session wrappers or rely on unrecorded completion order. This is explicit grouped concurrency, not arbitrary interleaving of wrapped calls. The outer orchestration remains sequential.

## Pull-based streams

`streamLlm(session, name, request, source, options?)` returns an async iterable of JSON chunks. `source(request)` is opened only inside the first live pull. Every chunk, EOF, failure and early cancellation is represented by a `name.next` or `name.return` boundary with complete request and chunk index. Frozen replay never opens the live source; changing consumption or cancellation leaves the recording.

`streamBytes(session, kind, name, request, source, options?)` accepts a caller-owned `AsyncIterable<Uint8Array>` transport and replays identical byte chunks, including non-UTF-8 values and split multibyte characters. Binary envelopes prevent lossy JSON conversion. Put connection/request identity in `request`; capture response status and headers through explicit boundaries if the orchestration reads them.

```js
for await (const chunk of streamBytes(session, 'tool', 'download.body', request, openBody)) {
  await consume(chunk);
}
```

These helpers preserve the adapter-visible chunk boundaries, order, exceptions and cancellation. They do not intercept sockets, TCP packets, TLS, HTTP framing hidden by a client, or retries performed outside the source. A caller's transport may buffer data internally. No claim of arbitrary transport-level fidelity is made.

Options: `maxChunks` defaults to 10000; `maxBytes` defaults to 16 MiB of canonical JSON (including base64/envelope overhead for byte streams); `clock` must be monotonic; `replayTiming` defaults to false. Optional timing replay caps each delay at 60 seconds and is not a real-time guarantee. Limits close the source and fail the orchestration. Do not overlap pulls with other wrappers.

## Isolated filesystem port

In published v0.4.0, start with `const fs = new FileOverlay(initialFiles).bind(session)` and await its five operations: `read`, `write`, `remove`, `list` and `snapshot`. All five are recorded filesystem boundaries. `list()` returns sorted paths; `snapshot()` returns binary envelopes keyed by path. Extra observations leave the tape and remain violations even if caught. Previously unrecorded observations require new capture; there is no silent tape migration.

Migration context: v0.3.0 exposed direct `overlay.read/write/remove/list/snapshot` instance methods whose observations were unrecorded. v0.4.0 removed all direct instance access (state is private); only `bind(session)` is public. Do not branch on the removed direct methods during replay.

Paths are relative POSIX file paths; absolute paths, traversal and directory names are rejected. Reads and writes copy bytes. Writes apply only after successful boundary matching. See [migration](upgrade-0.3.md).

This is a virtual filesystem supplied explicitly to your orchestration. It does not intercept host `fs`, Git, shell processes, symlinks or permissions. Frozen reads return recorded data. Testing changed repository code still requires fresh live tests; an overlay is not proof that those tests passed.

### Verify a parser against recorded files

Run the [offline overlay example](../examples/overlay.mjs) from the repository root:

```sh
npm run build
node examples/overlay.mjs
```

The virtual file `count.txt` contains `42` followed by a newline. The baseline lists the files, reads the first one and rejects the newline. Trimming the text fixes the parser while making the same two requests. With default strict matching, a candidate that also calls `snapshot()` cannot be judged, even if it catches the error.

```json
{
  "calls": ["overlay.list", "overlay.read"],
  "baseline": "still_failing",
  "trimmed": "fixed",
  "extra": { "verdict": "cannot_judge", "callName": "overlay.snapshot" }
}
```

All file operations go through `overlay.bind(session)`. The example keeps the tape in memory and neither changes nor intercepts files on the host. It checks the application's response to recorded inputs. To test changed repository files, run the repository's tests again.
