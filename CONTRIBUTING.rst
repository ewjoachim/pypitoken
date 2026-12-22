Contributing
============

You're welcome to come and bake delicious macaroons with us :)

This project uses uv_ and pre-commit_.

.. _uv: https://docs.astral.sh/uv/
.. _pre-commit: https://pre-commit.com

I want to run the CI checks locally
-----------------------------------

.. code-block:: console

    $ uv run pytest
    $ uv run prek run --all-files
    $ uv run --group docs sphinx-build -EW docs docs/_build/html
