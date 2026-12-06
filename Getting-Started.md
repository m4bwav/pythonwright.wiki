New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python). On Windows the hooks start it with `py -3`, the launcher the python.org installer adds.
2. pythonwright itself, as below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

```text
/plugin marketplace add m4bwav/pythonwright
/plugin install pythonwright@pythonwright
```

Restart the agent so the hooks load. Or copy `skills/pythonwright/` into your agent's skills folder; the skill alone needs no Python, only the hooks and scripts do.

## A first check

Ask the agent to run `python3 --version` on Windows. With the hooks on, the call is refused and the agent is told to use `python` or `py -3` instead, because the `python3` Store stub exits 49 and prints nothing.

To run the tests from a clone:

```sh
git clone https://github.com/m4bwav/pythonwright.git
cd pythonwright
python -m unittest discover -s tests
```

All 10 tests should pass.
