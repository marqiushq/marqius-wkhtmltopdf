**A device's own web panel with a self-signed certificate now loads, as it does with wkhtmltopdf.**

- wkhtmltopdf takes a page from an HTTPS server whose certificate does not verify, and prints "Warning: SSL error ignored". marqius-wkhtmltopdf refused every such certificate, so a program taking a picture of its own panel at `https://localhost:<port>` (a Raspberry Pi project, for example) got none.
- Now such a certificate is taken from this computer itself (`localhost`, 127.x.x.x, `::1`), reached directly, with the same "Warning: SSL error ignored". Every other server's certificate is still checked, because a run sends the login, the cookies, the extra headers and the form fields with its requests.
- To take one from any server, as wkhtmltopdf does, add `--marqius-ignore-ssl-errors`, or set `MARQIUS_IGNORE_SSL_ERRORS=1` where a program cannot add options (Odoo, a wrapper library). Use either only for servers you trust. The web service (`serve`) refuses the option from a request.

Every file below was built by this repository's release workflow on GitHub's own machines, with build provenance and a software bill of materials (SBOM). Check a file before you run it:

```
gh attestation verify marqius-wkhtmltopdf-linux-x86_64 -R marqiushq/marqius-wkhtmltopdf
```

Check a Docker image with:

```
gh attestation verify oci://marqius/wkhtmltopdf:0.12.19 -R marqiushq/marqius-wkhtmltopdf
```
