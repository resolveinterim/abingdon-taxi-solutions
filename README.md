# Abingdon Taxi Solutions

This repository is intended for use with the [AI TrustBOM tutorial](https://github.com/resolveinterim/aitrustbom-releases/blob/main/docs/tutorial/README.md).

For the tutorial, **we are Abingdon Taxi Solutions**, an AI-first taxi
services company. Our customers want better driver, manager, and owner
experiences, and they want to know how we use AI to provide them.

This is a sample **Git evidence repository**, not a runnable taxi application. The code held 
here already uses an OpenAI model (`requirements.txt` and `config/models.yaml`). The
tutorial adds a Gemini model in a pull request, then an MCP
connection, one tracked change at a time. The scanner produces draft, cited
evidence that stays in the repository and is maintained as the code evolves.

## Getting started

The tutorial provides all of the steps to get started, but here is a quick summary:

1. The full install options are available from the [install page](https://aitrustbom.com/install/). For npm users, run:

	```sh
	npm install --global trustbom
	```

2. Fork this repository on GitHub, clone your fork, and run:

	```sh
	cd abingdon-taxi-solutions
	trustbom scan
	```

## See also
AI TrustBOM website: [https://aitrustbom.com](https://aitrustbom.com)
