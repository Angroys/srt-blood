# srt-blood: a port of the Python library srt in Blood

srt-blood is an independent port of part of the Python library [srt](https://github.com/cdown/srt) 3.5.3 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: SRT subtitles: read, sort and write. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/formats.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`parse` with `ignore_errors`, `compose` with all options, `sort_and_reindex`, `make_legal_content`, `Subtitle.to_srt`, `srt_timestamp_to_timedelta` and `timedelta_to_srt_timestamp`

**Limits:** `parse` reads the whole text before it returns the first subtitle, and writes no log messages. A number with more than 12 digits, a NUL in a subtitle that is written, and subtitles with and without an index at the same time are refused. None of the command line tools.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/srt-blood.git
cd srt-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("srt")
```

## Tests

5 tests in Blood, and 3147 cases with the same result as the original. The port refused 2 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Read 1,000 subtitles | 9.18 | 1.7 | 5.4 times faster |
| Write 1,000 subtitles | 5.41 | 1.17 | 4.6 times faster |
| Read one time | 0.00245 | 0.00142 | 1.7 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can srt-blood replace the Python library srt?

Only for the part it covers: `parse` with `ignore_errors`, `compose` with all options, `sort_and_reindex`, `make_legal_content`, `Subtitle.to_srt`, `srt_timestamp_to_timedelta` and `timedelta_to_srt_timestamp`. `parse` reads the whole text before it returns the first subtitle, and writes no log messages. A number with more than 12 digits, a NUL in a subtitle that is written, and subtitles with and without an index at the same time are refused. None of the command line tools. For input it does not cover it stops with an error. You build it yourself, and importing srt still loads the original.

### Is srt-blood faster than srt?

In the main task (Read 1,000 subtitles) this project measured 9.18 ms for the original and 1.7 ms for the Blood version, which is 5.4 times faster. No measured task was slower.

### Does srt-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
