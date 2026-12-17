.. _installation:

Installation
============

``arango-ai-sdk`` requires Python 3.12 or newer.

Install with pip
----------------

.. code-block:: bash

   pip install arango-ai-sdk

Install with uv
---------------

.. code-block:: bash

   uv add arango-ai-sdk

Pre-release builds
------------------

Release candidates are published to PyPI too. ``pip install arango-ai-sdk``
skips them, so to try one, pin its version (for example ``0.2.0rc1``):

.. code-block:: bash

   pip install arango-ai-sdk==<version>

Install from source
-------------------

Install `uv <https://docs.astral.sh/uv/>`_, then:

.. code-block:: bash

   git clone https://github.com/arangoml/arango-ai-sdk
   cd arango-ai-sdk
   uv sync

``uv sync`` creates ``.venv``. Activate it before running a script that
imports the SDK:

.. code-block:: bash

   source .venv/bin/activate          # macOS and Linux
   .venv\Scripts\Activate.ps1         # Windows PowerShell

Verify the installation
-----------------------

.. code-block:: python

   import arango_ai_sdk

   print(arango_ai_sdk.__version__)
