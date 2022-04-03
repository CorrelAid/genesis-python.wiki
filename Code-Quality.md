## CI/CD

We use [Github workflows](https://docs.github.com/en/actions/using-workflows) for our pipeline.

Our pipeline can be found [here](https://github.com/CorrelAid/genesis-python/tree/main/.github/workflows) and the runs of the pipeline are visible under [Actions](https://github.com/CorrelAid/genesis-python/actions).

We use the following tools:
- poetry for managing dependencies and publishing the package
- pytest for tests
- pytest-cov for test coverage
- black for autoformatting
- isort for sorting and grouping Python import statements
- flake8 for linting and complexity
- pylint for linting
- bandit for security
- safety for security
- mypy for static type checking
- pdoc3 for generating documentation

## Resources

- [Python Code Quality](https://testdriven.io/blog/python-code-quality/)
- [Automate Python workflow using pre-commits: black and flake8](https://ljvmiranda921.github.io/notebook/2018/06/21/precommits-using-black-and-flake8/)
- [5 Awesome Tools for Python Code Quality](https://www.madelyneriksen.com/blog/awesome-python-code-quality-tools/)
