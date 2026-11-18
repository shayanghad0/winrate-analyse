# Security Policy

## Supported Versions

This is a small personal-use project with no formal release cycle. Security
fixes are applied to the latest state of the `main` branch only.

| Version | Supported |
| --- | --- |
| `main` (latest) | :white_check_mark: |
| Older commits | :x: |

## Reporting a Vulnerability

If you discover a security issue, please **do not open a public GitHub issue**.
Instead, report it privately by email to:

**Shayanghad0@gmail.com**

Include as much of the following as you can:

- A description of the vulnerability and its potential impact.
- Steps to reproduce, including a minimal proof of concept if possible.
- The version/commit and platform you tested on.

You should receive an acknowledgement within **7 days**. I will work with you
on a fix and coordinate disclosure; please allow a reasonable window before
public disclosure. If the issue is accepted, you will be credited in the fix
unless you prefer to remain anonymous.

## Security Notes for Users

- **Your data stays local.** The tool makes no network requests. It reads data
  through the locally running MetaTrader 5 terminal and writes only to files in
  this directory.
- **No credentials are stored by this tool.** MT5 login is handled entirely by
  the MetaTrader 5 terminal. The tool never asks for or saves your broker
  password.
- **Protect your exported data.** `trades.json` and `report.html` contain
  sensitive information: account login, name, server, balance, equity, and your
  complete trading history. `trades.json` is listed in `.gitignore` for this
  reason; `report.html` is not, so take care not to commit it by accident. Do
  not commit, upload, or share either file without redacting this information.
- **Review before sharing.** If you share a report or a bug report that
  includes sample data, strip account identifiers and financial figures first.
- **Use official packages.** Install `MetaTrader5` from PyPI. Be cautious of
  similarly named packages from untrusted sources.
