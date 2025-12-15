## kyrylo-test-mac

Python project managed with `uv`.

### Setup
- Install uv if needed: `python3 -m pip install --user uv`
- Create the env (already created): `python3 -m uv venv`
- Activate: `source .venv/bin/activate`

### Usage
- Run the sample script: `python main.py`
- Add dependencies: `python3 -m uv add <package>`
- Export a lockfile: `python3 -m uv export --no-dev --output requirements.txt`
