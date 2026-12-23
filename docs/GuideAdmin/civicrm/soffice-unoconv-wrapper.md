# Problem
unoconv is unmaintained and no longer works with recent LibreOffice versions. On a current Debian, for example:

```
File "/usr/bin/unoconv", line 1012, in convert
    inputurl = unohelper.absolutize(self.cwd, unohelper.systemPathToFileUrl(inputfn))
AttributeError: module 'unohelper' has no attribute 'absolutize'
```

CiviOffice only reports `Unoconv: Return code 0 expected, but is 1`, which makes the cause hard to find.

# Solution
A small bash script, `scripts/soffice-unoconv-wrapper.sh`, that can be entered as *Path to the unoconv executable* in the existing *Local Universal Office Converter (unoconv)* renderer. No PHP change is needed.

- It accepts the options CiviOffice passes (`-v -f <format> -o <outputFile> <inputFile>`) and calls `soffice --headless --convert-to <format>` directly. Other unoconv options are accepted and ignored.
- It answers `--version` with `unoconv 0.9.0 (soffice-unoconv-wrapper)`, so the `isReady()` probe (`/^unoconv (\d+)\.(\d+)/`) passes.
- It uses the temporary `HOME` set by CiviOffice for the LibreOffice profile, with a fallback to a temporary directory when `HOME` is missing or not writable.
- It checks that an output file was actually produced, since `soffice` may exit with 0 on failure, and returns 1 with a message on stderr otherwise. The message ends up in the CiviOffice log.
- Optional environment variables: `SOFFICE_BINARY` (path to soffice) and `UNOCONV_WRAPPER_LOG` (log every call with its arguments).
- Requirements: LibreOffice only (e.g. `libreoffice-writer`). Neither unoconv nor Python, `python3-uno` or `python3-packaging` is needed.