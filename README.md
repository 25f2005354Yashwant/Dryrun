# DryRun

DryRun is a visual dry-run tool for Python. You paste code and it actually runs in the browser. You can then step forward and backward through every line, watching variables change, array pointers move, DP tables fill in and the call stack grow and shrink during recursion.

I built it because "dry run this code" comes up in almost every DSA viva and interview, and I was still doing it on paper.

## Features

- Runs your code with real Python 3 (Pyodide) and records each line, call and return with `sys.settrace`, so the trace is exact
- Draws lists as boxes with pointer labels (`lo`, `hi`, `mid`, `i`, `j`, `slow`, `fast`…) underneath, and highlights the cells that changed
- Shows 2D lists as a DP table with the current `[i][j]` cell marked
- Draws linked lists as chains of nodes and binary trees as trees
- Shows the full call stack for recursion, with return values
- Counts how many times each line has run, which makes O(n) and O(n²) easy to see
- Supports `input()` through an input box, and stops after 4,000 steps to catch infinite loops
- Uses Claude for three things: explaining the current step, giving time and space complexity, and explaining why a run failed
- Converts C, C++, Java or JavaScript code to Python with Claude, then traces it

## Run it

Open `index.html` in a browser. It is one file with no build step and no server. The Claude features work when the page is opened as a Claude artifact.

Keyboard: ← and → step through the run, and Space plays or pauses it.

## Built with

Claude.ai chat and Claude artifacts (the `sample` capability lets the page call Claude), Pyodide, and plain HTML, CSS and JavaScript.
