<a href="https://github.com/company-play/fast-artifact/blob/main/bench/README.md#numbers">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/company-play/fast-artifact/main/docs/bench-dark.svg">
    <img src="https://raw.githubusercontent.com/company-play/fast-artifact/main/docs/bench-light.svg" alt="Upload time and download time, the stock actions against fast-artifact. Playwright report and test log (24 tests: traces, videos, screenshots; 163 MiB): upload 6.55 s against 2.88, download 22.38 s against 5.70. Docker image (docker save of node:24, one tar; 1.1 GiB): upload 35.01 s against 5.08, download 65.99 s against 8.92. Rust build (target/release of bat 0.27.0; 501 MiB): upload 17.37 s against 4.07, download 31.80 s against 5.48." width="900">
  </picture>
</a>

# upload-artifact v5

A drop-in replacement for `actions/upload-artifact@v5`, several times faster: the same inputs, the
same outputs, and an ordinary zip that the stock actions, `gh run download` and the browser read.

```diff
- - uses: actions/upload-artifact@v5
+ - uses: company-play/upload-artifact@v5
```

This is v5.0.0, the v5 line: it behaves as `actions/upload-artifact@v5.0.0`, the newest stock
v5 release ([compatibility](https://github.com/company-play/fast-artifact/blob/main/docs/compatibility.md)).

It is a release of [fast-artifact](https://github.com/company-play/fast-artifact): the
action's definition, the file that starts it, and its binaries for Linux and macOS, x64 and
arm64. The source, the benchmark and its numbers are there.

Built by [Play Compute](https://compute.play.fast): GitHub Actions runners you switch to by
changing `runs-on`, billed per millisecond.
