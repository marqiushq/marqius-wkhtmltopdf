**A security fix for computers with Chrome or Chromium installed: a page's scripts can no longer read the computer's files through the browser. Update if you convert HTML you do not control.**

- A page whose script needs what marqius-wkhtmltopdf does not run itself (`fetch`, `XMLHttpRequest`, modules) ran again in Chrome or Chromium when one was installed. There, its scripts could read any file on the computer into the PDF, even with local files blocked (the default) or limited by `--allow`, and the run ended without a warning.
- Now a browser is used only with `--enable-local-file-access`, when the page may read every local file anyway. By default and with `--allow`, such a page prints as marqius-wkhtmltopdf's own run of its scripts leaves it, as on a computer with no browser; `--debug-javascript` says why no browser was used.
- Not affected: the Docker images (they have no browser), computers without Chrome or Chromium, and runs with `MARQIUS_NO_BROWSER` set.

Every file below was built by this repository's release workflow on GitHub's own machines, with build provenance and a software bill of materials (SBOM). Check a file before you run it:

```
gh attestation verify marqius-wkhtmltopdf-linux-x86_64 -R marqiushq/marqius-wkhtmltopdf
```

Check a Docker image with:

```
gh attestation verify oci://marqius/wkhtmltopdf:0.12.18 -R marqiushq/marqius-wkhtmltopdf
```
