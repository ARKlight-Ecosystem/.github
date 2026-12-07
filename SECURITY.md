# Security Policy

## Supported versions

Only the latest release of each project is supported:

- **ARKlight**: the latest release on [PyPI](https://pypi.org/project/arklight/) (the `main` channel).
- **ARKlight-Alpha** is the in-development channel and is not supported for security fixes. Issues found there are fixed forward.
- Other repos (C_ARKlight, IDE-Plugins, Viewer, etc.): latest release or `main`.

## Scope

The usage described in the documentation is supported. Using undocumented parts of the
compiler, or building sites in ways the docs don't describe, is not. Problems that only
arise from such usage are treated as problems in that site, not in ARKlight.

Examples of in-scope reports: the compiler emitting output that executes strings as code
(ARKlight's runtime promises "no eval, no new Function"), output that allows script
injection from site content, or unsafe handling of `.ark` bundles in the Viewer.

## Reporting a vulnerability

Please report privately using GitHub's **Security → Report a vulnerability** button on the
affected repository. If that isn't available, open a minimal issue asking for a private
contact channel, without including any details.

Include the steps and a small example to reproduce the problem, plus the ARKlight version.

Please don't discuss a suspected vulnerability publicly until it has been addressed.

## AI-assisted reports

If you use AI tools to find or write up an issue, a human must verify that it is real and
reproducible before reporting it, and the report should say that tools were used.
Unreviewed, automatically generated reports will be closed.
