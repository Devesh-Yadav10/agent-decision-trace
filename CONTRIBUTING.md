# Contributing

1. Pick an [issue](https://github.com/tonydzi/agent-decision-trace/issues) or open one. A small question is fine too.
2. Change the code. Python 3.9+, standard library only, everything in `agent_decision_trace/decision_trace.py`.
3. Add a test that fails without your change. Its docstring says what it guards against.
4. Run `python3 -m unittest discover -s tests`. GitHub runs the same on macOS, Linux and Windows.

Use invented data only: no real transcripts, names, keys or journals. For fake secrets in tests, build the string from pieces, so that scanners stay quiet.

Pull requests written with an AI agent are welcome. Say so, and run the tests yourself.
