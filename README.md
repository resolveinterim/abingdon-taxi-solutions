# Abingdon Taxi Solutions

This repository is intended for use with the [AI TrustBOM tutorial](https://github.com/resolveinterim/aitrustbom-releases/blob/main/docs/tutorial/README.md).

For the tutorial, **we are Abingdon Taxi Solutions**, an AI-first taxi
services company. Our customers want better driver, manager, and owner
experiences, and they want to know how we use AI to provide them.

This is a sample **Git evidence repository**, not a runnable taxi application.
The code held here already uses an OpenAI model (`requirements.txt` and
`config/models.yaml`). The tutorial adds a Gemini model in a pull request, then
an MCP connection, one tracked change at a time. The scanner produces draft,
cited evidence, not proof of an operational deployment. Read
[our service description](service/experience.md) for the business context.

## Getting started

The tutorial provides all of the steps to get started, but here is a quick summary:

1. You need Git and the `trustbom` CLI. The full install options are on the
   [install page](https://aitrustbom.com/install/). For npm users, run:

   ```sh
   npm install --global trustbom
   ```

2. Fork this repository on GitHub, clone your fork, and run:

   ```sh
   cd abingdon-taxi-solutions
   trustbom scan
   ```

The `workshop/` files are artefacts for the tutorial, so the scan ignores them until
the tutorial copies them to recognized paths. Until a sign-off is merged to the default
branch via a pull request, `trustbom export` and `trustbom answer` refuse to respond
from an unapproved draft.

All scenario data and the customer's [sample RFI](rfi/request.csv) are
synthetic. Do not put real employee records or confidential customer questions
in this public repository.

Licence terms: <https://aitrustbom.com/legal/terms/>. Privacy policy:
<https://aitrustbom.com/legal/privacy/>.

## See also

AI TrustBOM website: <https://aitrustbom.com>
