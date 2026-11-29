# Directives

Every directive of `ngx_http_brotli_filter_module` and
`ngx_http_brotli_static_module`. Directives marked *Not in google/ngx_brotli*
are extensions; the rest behave as in
[google/ngx_brotli](https://github.com/google/ngx_brotli), except where
[Migrating](migrating.md#what-behaves-differently) says otherwise.

| Directive | Default | Context |
|---|---|---|
| [`brotli_static`](#brotli_static) | `off` | `http`, `server`, `location` |
| [`brotli`](#brotli) | `off` | `http`, `server`, `location`, `if` |
| [`brotli_types`](#brotli_types) | `text/html` | `http`, `server`, `location` |
| [`brotli_buffers`](#brotli_buffers) | `32 4k\|16 8k` | `http`, `server`, `location` |
| [`brotli_comp_level`](#brotli_comp_level) | `6` | `http`, `server`, `location` |
| [`brotli_window`](#brotli_window) | `512k` | `http`, `server`, `location` |
| [`brotli_min_length`](#brotli_min_length) | `20` | `http`, `server`, `location` |
| [`brotli_reuse_memory`](#brotli_reuse_memory) | `on` | `http`, `server`, `location` |
| [`brotli_retention_policy`](#brotli_retention_policy) | `aggressive` | `http`, `server`, `location` |
| [`brotli_idle_encoders`](#brotli_idle_encoders) | `4` | `http` |
| [`brotli_thread_pool`](#brotli_thread_pool) | `off` | `http`, `server`, `location` |
| [`brotli_parallel_segment_size`](#brotli_parallel_segment_size) | `1m` | `http`, `server`, `location` |
| [`brotli_parallel_tasks`](#brotli_parallel_tasks) | `4` | `http`, `server`, `location` |
| [`brotli_parallel_compressors`](#brotli_parallel_compressors) | `4` | `http` |

## `brotli_static`

<dl class="directive">
<dt>Syntax</dt><dd><code>brotli_static on|off|always</code></dd>
<dt>Default</dt><dd><code>off</code></dd>
<dt>Context</dt><dd><code>http</code>, <code>server</code>, <code>location</code></dd>
</dl>

Enables or disables checking for pre-compressed files with the `.br` extension.
With `always`, the pre-compressed file is served whether or not the client
supports it.

To serve `file.js.br` in place of `file.js`, create it next to the original with `brotli -q 11 file.js` (brotli keeps the input file).

## `brotli`

<dl class="directive">
<dt>Syntax</dt><dd><code>brotli on|off</code></dd>
<dt>Default</dt><dd><code>off</code></dd>
<dt>Context</dt><dd><code>http</code>, <code>server</code>, <code>location</code>, <code>if</code></dd>
</dl>

Enables or disables on-the-fly compression of responses.

## `brotli_types`

<dl class="directive">
<dt>Syntax</dt><dd><code>brotli_types &lt;mime_type&gt; [..]</code></dd>
<dt>Default</dt><dd><code>text/html</code></dd>
<dt>Context</dt><dd><code>http</code>, <code>server</code>, <code>location</code></dd>
</dl>

Compresses responses with the listed MIME types as well as `text/html`, which is
always compressed. The special value `*` matches any MIME type.

## `brotli_buffers`

<dl class="directive">
<dt>Syntax</dt><dd><code>brotli_buffers &lt;number&gt; &lt;size&gt;</code></dd>
<dt>Default</dt><dd><code>32 4k|16 8k</code></dd>
<dt>Context</dt><dd><code>http</code>, <code>server</code>, <code>location</code></dd>
</dl>

Sets the number and size of the buffers that hold compressed output. The default
is one memory page per buffer, up to 128k in total.
google/ngx_brotli accepts this directive but ignores it; here it works the same
way as [`gzip_buffers`](https://nginx.org/en/docs/http/ngx_http_gzip_module.html#gzip_buffers).

## `brotli_comp_level`

<dl class="directive">
<dt>Syntax</dt><dd><code>brotli_comp_level &lt;level&gt;</code></dd>
<dt>Default</dt><dd><code>6</code></dd>
<dt>Context</dt><dd><code>http</code>, <code>server</code>, <code>location</code></dd>
</dl>

Sets the Brotli quality (compression level), from `0` to `11`.

## `brotli_window`

<dl class="directive">
<dt>Syntax</dt><dd><code>brotli_window &lt;size&gt;</code></dd>
<dt>Default</dt><dd><code>512k</code></dd>
<dt>Context</dt><dd><code>http</code>, <code>server</code>, <code>location</code></dd>
</dl>

Sets the Brotli window size. Acceptable values are `1k`, `2k`, `4k`, `8k`, `16k`,
`32k`, `64k`, `128k`, `256k`, `512k`, `1m`, `2m`, `4m`, `8m` and `16m`.
When the response length is known, a smaller window is used if it is enough.

## `brotli_min_length`

<dl class="directive">
<dt>Syntax</dt><dd><code>brotli_min_length &lt;length&gt;</code></dd>
<dt>Default</dt><dd><code>20</code></dd>
<dt>Context</dt><dd><code>http</code>, <code>server</code>, <code>location</code></dd>
</dl>

Sets the minimum length of a response that will be compressed. The length comes
only from the `Content-Length` response header.

## `brotli_reuse_memory`

<dl class="directive">
<dt>Syntax</dt><dd><code>brotli_reuse_memory on|off</code></dd>
<dt>Default</dt><dd><code>on</code></dd>
<dt>Context</dt><dd><code>http</code>, <code>server</code>, <code>location</code></dd>
</dl>

Enables or disables reusing encoders between responses. When on, each worker
keeps up to [`brotli_idle_encoders`](#brotli_idle_encoders) idle encoders, so a response can reuse the
window, match finder and buffers a previous one allocated. How much memory an idle encoder keeps is set by
[`brotli_retention_policy`](#brotli_retention_policy). When off, every response gets a new encoder that is
freed when the response is complete, as with google/ngx_brotli.

<p class="ext">Not in google/ngx_brotli.</p>

See [Memory and encoder reuse](memory.md).

## `brotli_retention_policy`

<dl class="directive">
<dt>Syntax</dt><dd><code>brotli_retention_policy aggressive | current_config | release_all | bounded &lt;size&gt;</code></dd>
<dt>Default</dt><dd><code>aggressive</code></dd>
<dt>Context</dt><dd><code>http</code>, <code>server</code>, <code>location</code></dd>
</dl>

Sets how much working memory an encoder keeps between responses. It matters only
when [`brotli_reuse_memory`](#brotli_reuse_memory) is on.

- `aggressive` keeps every buffer, so a worker allocates only what its largest
  responses grow into. This is the fastest option, but each worker keeps memory
  for its largest responses at [`brotli_comp_level`](#brotli_comp_level) 11 with a 16m [`brotli_window`](#brotli_window).
- `current_config` keeps buffers only while they suit the current level and
  window. They are released when the encoder is reused for a location with
  different settings.
- `bounded <size>` keeps buffers while they fit within `size`, and releases them
  after a response that grew past it.
- `release_all` keeps nothing between responses; only the encoder itself is reused.

Idle encoders are reused only by locations with the same retention policy; when a
worker's [`brotli_idle_encoders`](#brotli_idle_encoders) slots are full, the least recently used encoder
is freed.

With [`brotli_thread_pool`](#brotli_thread_pool), an idle compressor keeps the encoders of up to
[`brotli_parallel_tasks`](#brotli_parallel_tasks) segments, and the policy applies to all of them
together. A response holds its compressor until it has been sent, including
while its segments wait for a free thread, so a worker keeps encoders for at
most [`brotli_parallel_compressors`](#brotli_parallel_compressors) compressors, idle or in use; other responses
allocate encoders for their segments and free them once they have been sent.

<p class="ext">Not in google/ngx_brotli.</p>

See [Memory and encoder reuse](memory.md#retention-policies).

## `brotli_idle_encoders`

<dl class="directive">
<dt>Syntax</dt><dd><code>brotli_idle_encoders &lt;number&gt;</code></dd>
<dt>Default</dt><dd><code>4</code></dd>
<dt>Context</dt><dd><code>http</code></dd>
</dl>

Sets how many idle encoders each worker keeps for reuse with
[`brotli_reuse_memory`](#brotli_reuse_memory) on, from `0` to `1024`; when they are all taken, the least
recently used one is freed. Compressors for [`brotli_thread_pool`](#brotli_thread_pool) are kept
separately, up to the same number. With `0` nothing is kept, so every response
gets a new encoder.

Idle encoders are reused only by locations with the same
[`brotli_retention_policy`](#brotli_retention_policy), so a worker that serves locations with several
policies may need more of them.

<p class="ext">Not in google/ngx_brotli.</p>

## `brotli_thread_pool`

<dl class="directive">
<dt>Syntax</dt><dd><code>brotli_thread_pool &lt;name&gt; | off</code></dd>
<dt>Default</dt><dd><code>off</code></dd>
<dt>Context</dt><dd><code>http</code>, <code>server</code>, <code>location</code></dd>
</dl>

Compresses responses on the named thread pool instead of in the worker's event
loop, so that a long response or a high [`brotli_comp_level`](#brotli_comp_level) does not hold up the
worker's other connections. The pool is declared with
[`thread_pool`](https://nginx.org/en/docs/ngx_core_module.html#thread_pool) in the
main context; a pool named `default` with 32 threads exists without being
declared. Requires NGINX built with `--with-threads`.

A response is cut into segments of [`brotli_parallel_segment_size`](#brotli_parallel_segment_size), and up to
[`brotli_parallel_tasks`](#brotli_parallel_tasks) of them are compressed on the pool's threads at once. They
are sent in order as they complete, while the next segments are read. A response
that fits in one segment is compressed in one piece by one thread. At
[`brotli_comp_level`](#brotli_comp_level) 2–9, every segment but the first also runs through the input
before it, a quarter of [`brotli_parallel_segment_size`](#brotli_parallel_segment_size) at most and never more
than the window, so that its back-references can reach into it: 256 KiB for 1m
segments with the default 512k window. At other levels a segment starts from
nothing, and back-references do not cross segment boundaries. Either way, a
response longer than one segment compresses worse than in one piece: on the
1 MB and 2.2 MB files of the [benchmarks](benchmarks.md), by 0.1–0.6% at levels
4–9 and by 3.8–5.2% at level 11. A flush (for example with `proxy_buffering off`) ends the current
segment early.

Every worker process has its own threads, so `worker_processes` times the pool's
`threads` run at once. A response being compressed holds up to
[`brotli_parallel_tasks`](#brotli_parallel_tasks) + 1 segments of input, their compressed output, and an
encoder for each segment.

<p class="ext">Not in google/ngx_brotli.</p>

See [Compressing on a thread pool](thread-pool.md).

## `brotli_parallel_segment_size`

<dl class="directive">
<dt>Syntax</dt><dd><code>brotli_parallel_segment_size &lt;size&gt;</code></dd>
<dt>Default</dt><dd><code>1m</code></dd>
<dt>Context</dt><dd><code>http</code>, <code>server</code>, <code>location</code></dd>
</dl>

Sets the size of the segments a response is cut into for [`brotli_thread_pool`](#brotli_thread_pool),
from `64k` to `16m`. At levels 2–9 a segment can refer back to at most a quarter
of its size of the input before it, and at other levels to none of it (see
[`brotli_thread_pool`](#brotli_thread_pool)), so the larger the segments, the
better a response compresses and, at levels 2–9, the less input is run through
twice, but the fewer of its segments are compressed at once, and the more memory
each of their encoders needs. Smaller segments spread responses over more
threads and compress worse.

<p class="ext">Not in google/ngx_brotli.</p>

## `brotli_parallel_tasks`

<dl class="directive">
<dt>Syntax</dt><dd><code>brotli_parallel_tasks &lt;number&gt;</code></dd>
<dt>Default</dt><dd><code>4</code></dd>
<dt>Context</dt><dd><code>http</code>, <code>server</code>, <code>location</code></dd>
</dl>

Sets how many segments of one response may be compressed, or wait to be sent, at
once with [`brotli_thread_pool`](#brotli_thread_pool), from `1` to `1024`. When they all are, NGINX stops
reading the response until the first of them has been sent.

<p class="ext">Not in google/ngx_brotli.</p>

## `brotli_parallel_compressors`

<dl class="directive">
<dt>Syntax</dt><dd><code>brotli_parallel_compressors &lt;number&gt;</code></dd>
<dt>Default</dt><dd><code>4</code></dd>
<dt>Context</dt><dd><code>http</code></dd>
</dl>

Sets for how many compressors used with [`brotli_thread_pool`](#brotli_thread_pool) each worker keeps
segment encoders, from `0` to `1024`, counting both idle ones and ones held by
responses. A response holds its compressor until it has been sent, including
while its segments wait for a free thread, so without a limit every response in
flight could keep the encoders a previous response grew. Responses beyond the
limit allocate encoders for their segments and free them once they have been
sent. Idle compressors are also limited by [`brotli_idle_encoders`](#brotli_idle_encoders). Requires
NGINX built with `--with-threads`.

A higher number lets more responses reuse encoders, and costs the memory of
their encoders: in single runs with a 4-thread pool and 32 connections on
jquery.min.js at level 9, `32` served 8% more requests per second than the
default, and the worker peaked at 168 MiB instead of 91 MiB. A pool whose
threads often all compress at once, such as `default` with 32 threads, may
benefit from a number closer to its threads, together with a higher
[`brotli_idle_encoders`](#brotli_idle_encoders).

<p class="ext">Not in google/ngx_brotli.</p>

See [Memory and encoder reuse](memory.md#with-a-thread-pool).
