## CI/CD

We use [Github workflows](https://docs.github.com/en/actions/using-workflows) for our pipeline.

Our pipeline can be found [here](https://github.com/CorrelAid/genesis-python/tree/main/.github/workflows) and the runs of the pipeline are visible under [Actions](https://github.com/CorrelAid/genesis-python/actions).

We use the following tools:
- [poetry](https://python-poetry.org/) for managing dependencies and publishing the package
- [pytest](https://docs.pytest.org/en/7.1.x/) for tests
- [pytest-cov](https://github.com/pytest-dev/pytest-cov) for test coverage
- [black](https://pypi.org/project/black/) for autoformatting
- [isort](https://pypi.org/project/isort/) for sorting and grouping Python import statements
- [flake9](https://pypi.org/project/flake9/) (wrapper for flake8 that supports `pyproject.toml` as config) for linting and complexity checks
- [pylint](https://pylint.pycqa.org/en/latest/) for linting, using the [.pylintrc](https://google.github.io/styleguide/pyguide.html#21-lint) from Google
- [bandit](https://bandit.readthedocs.io/en/latest/) for security
- [safety](https://github.com/pyupio/safety) for security
- [mypy](https://mypy.readthedocs.io/en/stable/) for static type checking
- [pdoc3](https://pdoc3.github.io/pdoc/) for generating documentation

## Resources

- [Python Code Quality](https://testdriven.io/blog/python-code-quality/)
- [Automate Python workflow using pre-commits: black and flake8](https://ljvmiranda921.github.io/notebook/2018/06/21/precommits-using-black-and-flake8/)
- [5 Awesome Tools for Python Code Quality](https://www.madelyneriksen.com/blog/awesome-python-code-quality-tools/)
- [McCabe’s Cyclomatic Complexity with Flow Graph (Example)](https://www.guru99.com/cyclomatic-complexity.html)
- [PEP 8 – Style Guide for Python Code](https://pep8.org/)
- [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
- [Type hints cheat sheet (Python 3)¶](https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html)
