# Tic Tac Toe

Simple single-file Tic-Tac-Toe web game.

How to run
- Open `index.html` directly in your browser (double-click). For best results open using an HTTP server.

Run a simple Python HTTP server from the project folder (PowerShell):

```powershell
python -m http.server 8000
# then open http://localhost:8000 in your browser
```

Controls
- Click a cell to place X or O.
- Toggle "Play vs computer" to play against a simple random CPU (easy).
- Press "New Game" to reset the board (scores persist per session).

Notes
- The CPU is intentionally simple (random choice) to keep the project minimal. You can extend it to use smarter logic (minimax) if you want.
