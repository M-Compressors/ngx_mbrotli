# ngx_mbrotli

**Brotli compression for NGINX, freenginx and Angie, written in Rust.**

A drop-in replacement for [google/ngx_brotli](https://github.com/google/ngx_brotli):
the same two modules, directives, defaults and variable, so existing
configurations keep working unchanged. Built with
[ngx-rust](https://github.com/nginx/ngx-rust) on the
[mbrotli](https://github.com/M-Compressors/mbrotli) encoder.

[![Tests](https://github.com/M-Compressors/ngx_mbrotli/actions/workflows/ci.yml/badge.svg?branch=main)][ci]
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](#license)

**[Documentation][site]** · [Installation][install] · [Configuration][config] · [Directives][directives] · [Thread pools][pool] · [Benchmarks][bench] · [Changelog](CHANGELOG.md)

## Why ngx_mbrotli

- **Several times the throughput.** With a 4-thread pool, one worker serves
  3.5–4.4 times as many requests as google/ngx_brotli at levels 4–6 on 85 KB to
  2.2 MB responses, and 4.5–14 times as many at levels 9–11.
- **Faster even in the event loop.** On an 85 KB script at level 9 it serves
  4.2× the requests per second without a thread pool, and needs half the CPU
  time per response at level 11 on long ones.
- **The event loop stays free.** `brotli_thread_pool default;` moves
  compression onto NGINX threads and spreads one long response over several of
  them.
- **Same bytes as Google's encoder, no C dependency.** mbrotli produces the
  output of Google's Brotli encoder at every level; there is no C Brotli
  library to vendor or build.
- **Small extras that matter.** `brotli_buffers` takes effect, encoders are
  reused between responses, and uncompressed fonts use Brotli's font mode.

Both modules, `ngx_http_brotli_filter_module` (compression on the fly) and
`ngx_http_brotli_static_module` (pre-compressed `.br` files), are built into
one dynamic library, so one `load_module` line loads both. Its sibling
[ngx_mzstd](https://github.com/M-Compressors/ngx_mzstd) has the same
extensions for Zstandard, and the two can be loaded together.

## Supported servers

| Server | Tested in CI | Install |
|---|---|---|
| NGINX 1.25.4 and newer | 1.28, 1.30, 1.31 | [packages][install] or [from source][building] |
| [freenginx](https://freenginx.org) | 1.31 | [from source][forks] |
| [Angie](https://angie.software) | 1.12 | [from source][forks] |

Prebuilt amd64 and arm64 packages for nginx.org's nginx (stable and mainline)
and for Debian's, Ubuntu's, RHEL's and Fedora's own nginx are published to
[Cloudsmith](https://cloudsmith.io/~m-compressors/repos/):

```sh
curl -1sLf 'https://dl.cloudsmith.io/public/m-compressors/ngx_mbrotli/setup.deb.sh' | sudo -E bash
sudo apt-get install nginx-module-mbrotli        # for nginx.org's nginx
sudo apt-get install libnginx-mod-http-mbrotli   # for Debian's or Ubuntu's nginx
```

See [Installation][install] for RPM-based distributions, mainline and which
package to pick. Package repository hosting is graciously provided by
[Cloudsmith](https://cloudsmith.com).

## Example

Compression on a thread pool, so that long responses and high levels do not hold
up the worker's event loop. NGINX must be built with `--with-threads`:

```nginx
load_module /path/to/libngx_mbrotli.so;

# The pool named `default` exists without being declared: 32 threads per worker
# process, shared with `aio threads`. To size compression on its own, declare
# a pool of its own and name it in `brotli_thread_pool`:
#
#     thread_pool brotli threads=4;

http {
    brotli on;
    brotli_comp_level 6;
    brotli_types text/plain text/css application/javascript application/json
                 image/svg+xml;
    brotli_static on;

    # Responses are cut into 1m segments; up to 4 of them per response are
    # compressed at once on the pool's threads.
    brotli_thread_pool default;
    brotli_parallel_segment_size 1m;
    brotli_parallel_tasks 4;

    server {
        listen 80;

        location / {
            root /var/www;
        }

        # Small API responses: compressing them in the event loop is cheaper.
        location /api/ {
            proxy_pass http://127.0.0.1:8080;
            brotli_thread_pool off;
        }
    }
}
```

Without `brotli_thread_pool` the module compresses in the event loop, as
google/ngx_brotli does. See the [directive reference][directives]
for every directive.

## Documentation

The [documentation website][site] covers:

- [Installation from packages][install] and [building from source][building],
  including [freenginx and Angie][forks];
- [Configuration][config], with a complete sample and ngx_mzstd side by side;
- guides to [thread pools][pool] and
  [memory and encoder reuse](https://m-compressors.github.io/ngx_mbrotli/memory.html);
- [every difference from google/ngx_brotli][migrating];
- the [directive][directives] and [variable](https://m-compressors.github.io/ngx_mbrotli/variables.html) reference;
- [benchmarks][bench] against google/ngx_brotli;
- [how it works](https://m-compressors.github.io/ngx_mbrotli/implementation.html) and [testing](https://m-compressors.github.io/ngx_mbrotli/testing.html).

The book's sources are in [`docs/`](docs/); see
[Documentation website](https://m-compressors.github.io/ngx_mbrotli/website.html) to build it locally.

## Contributing

Bug reports and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md)
for the setup and the checks a change must pass, and follow the
[Code of Conduct](CODE_OF_CONDUCT.md). If the module behaves differently from
google/ngx_brotli with the same configuration, open an issue with the
[Differs from google/ngx_brotli](https://github.com/M-Compressors/ngx_mbrotli/issues/new?template=compatibility.yml)
template. Report security vulnerabilities privately as described in
[SECURITY.md](SECURITY.md), not as public issues.

## License

MIT; see [LICENSE](LICENSE). The directives and their behaviour follow
[google/ngx_brotli](https://github.com/google/ngx_brotli) (BSD 2-Clause).

[site]: https://m-compressors.github.io/ngx_mbrotli/
[install]: https://m-compressors.github.io/ngx_mbrotli/installation.html
[building]: https://m-compressors.github.io/ngx_mbrotli/building.html
[forks]: https://m-compressors.github.io/ngx_mbrotli/building.html#nginx-forks
[config]: https://m-compressors.github.io/ngx_mbrotli/configuration.html
[directives]: https://m-compressors.github.io/ngx_mbrotli/directives.html
[pool]: https://m-compressors.github.io/ngx_mbrotli/thread-pool.html
[migrating]: https://m-compressors.github.io/ngx_mbrotli/migrating.html
[bench]: https://m-compressors.github.io/ngx_mbrotli/benchmarks.html
[ci]: https://github.com/M-Compressors/ngx_mbrotli/actions/workflows/ci.yml
