# arango-ai-sdk

[![PyPI](https://img.shields.io/pypi/v/arango-ai-sdk)](https://pypi.org/project/arango-ai-sdk/)
[![Python](https://img.shields.io/pypi/pyversions/arango-ai-sdk)](https://pypi.org/project/arango-ai-sdk/)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue)](https://github.com/arangoml/arango-ai-sdk/blob/main/LICENSE)

Python SDK for **AutoGraph** in the Arango AI Suite. Upload your documents, build a context graph
from them, and ask questions over it, without handling endpoints, auth headers, JSON shapes, error
codes, or polling loops yourself.

The SDK covers four services:

| Service                 | Role                                                  | In the SDK                                  |
| ----------------------- | ----------------------------------------------------- | ------------------------------------------- |
| **ACP**                 | Authentication, projects, and secret profiles         | `client.project`, `client.secret_profile`   |
| **FileManager**         | File upload and category labeling                     | `client.files`                              |
| **AutoGraph**           | Ingestion: corpus build, strategizing, orchestration  | `project.autograph`                         |
| **Retriever (AutoRag)** | Querying the built context graph                      | `project.autorag`                           |

## What you can do

- Sign in to an Arango AI Suite deployment. The SDK renews the session token for you.
- Create and look up projects.
- Store model API keys as secret profiles, so the keys never travel through your code again.
- Upload files or whole folders under a category.
- Deploy AutoGraph and build the graph in one call: corpus build, strategy choice, and import.
- Deploy a retriever and ask questions in local, global, or unified mode.
- Catch failures as named exceptions instead of checking status codes.

## Requirements

- Python 3.12 or newer
- An Arango AI Suite deployment with AutoGraph, and a database user that can sign in to it
- An API key for an OpenAI-compatible chat and embedding model

## Install

```bash
pip install arango-ai-sdk
```

## Quickstart

```python
from pathlib import Path

from arango_ai_sdk import ArangoAIClient

client = ArangoAIClient(
    base_url="https://<your-deployment>:8529",
    username="root",
    password="<password>",
)

project = client.project.create(project_name="quickstart", project_type="autograph")
key = client.secret_profile.create(
    name="quickstart-key", secret="<model API key>", provider="openai"
)

# Every file directly inside the folder is uploaded under the category "articles".
client.files.upload_folder(Path("docs"), scope=["quickstart", "articles"])

models = dict(
    chat_api_provider="openai",
    embedding_api_provider="openai",
    chat_secret_profile_id=key.profile_id,
    embedding_secret_profile_id=key.profile_id,
    chat_model="gpt-4o",
    embedding_model="text-embedding-3-small",
)
project.autograph.deploy(fps_recovery_username="root", **models)
project.autograph.wait_until_ready()
project.autograph.ingest(["articles"])

rag = project.autorag.deploy(**models).autorag
rag.wait_until_ready()
print(rag.ask("What are these documents about?").result)

rag.undeploy()
project.autograph.undeploy()
client.close()
```

Use a new project name for each run. The SDK cannot delete projects yet, so creating one with a
name that is already taken fails.

## Documentation and examples

- User guide and API reference: [arango-ai-sdk-reference.arango.ai](http://arango-ai-sdk-reference.arango.ai/)
- A step-by-step notebook with a 50-article corpus: [`examples/sdk-demo`](https://github.com/arangoml/arango-ai-sdk/tree/main/examples/sdk-demo)

## Pre-release builds

Release candidates are published to TestPyPI before they reach PyPI. To try one:

```bash
pip install --pre -i https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple/ arango-ai-sdk
```

`--extra-index-url` is needed because the SDK's dependencies are on PyPI, not on TestPyPI.

## Versioning

The SDK follows semantic versioning. Changes are listed in the
[changelog](https://github.com/arangoml/arango-ai-sdk/blob/main/CHANGELOG.md).

## Development

The project is managed with [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/arangoml/arango-ai-sdk
cd arango-ai-sdk
uv sync                    # create the environment in .venv
uv run pre-commit install  # enable the git hooks
make check                 # lint + typecheck + dependency check + tests
```

Activate the environment with `source .venv/bin/activate` on macOS and Linux, or
`.venv\Scripts\Activate.ps1` in Windows PowerShell. Without `make`, as on a default Windows setup,
run the commands from the table below with `uv run`.

| Command          | What it runs                        |
| ---------------- | ----------------------------------- |
| `make lint`      | `ruff check`                        |
| `make format`    | `ruff format`                       |
| `make typecheck` | `ty check`                          |
| `make deptry`    | dependency hygiene check            |
| `make test`      | `pytest`                            |
| `make build`     | `uv build` (wheel + sdist)          |
| `make docs`      | Sphinx user docs, see [`docs/README.md`](https://github.com/arangoml/arango-ai-sdk/blob/main/docs/README.md) |

## License

Apache License 2.0. See [LICENSE](https://github.com/arangoml/arango-ai-sdk/blob/main/LICENSE).
