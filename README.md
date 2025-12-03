# Standard Python project boilerplate

This is a standard start point for a regular python project. 

using:

uv: python virtual env manager [https://docs.astral.sh/uv/]

```bash
# installation:
curl -LsSf https://astral.sh/uv/install.sh | sh
```

ruff: linter [https://docs.astral.sh/ruff/]

## After you meet prerequisite

```bash
# create virtual environment 
uv sync <package name>

# add package
uv add <package name>

# add package
uv add --dev <package name>

# remove package
uv remove <package name>
```