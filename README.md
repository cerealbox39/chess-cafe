# Chess Café

[Play Chess Café](https://chess-cafe-six.vercel.app/) · V5

Play a game, try a move before committing to it, or work through a guided position or puzzle. Progress stays in your browser.

## Run locally

From the repository root, put the engine files in the directory the game expects, then serve the game with Python 3.

```sh
mkdir -p engine
cp stockfish-19-lite-single.js stockfish-19-lite-single.wasm NOTICE.txt engine/
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost](http://127.0.0.1:8000/). On Windows, you can create `engine` and copy the three files in Explorer, then run `py -m http.server 8000 --bind 127.0.0.1`. Use HTTP so the browser can load the chess engine.

The game, artwork, fonts and chess rules are embedded in `index.html`. The standalone `chess.js` is included alongside it. The optional background recording is excluded. To add your own licensed track, put it at `window-seat.mp3` in the root. Without it, the browser may report a missing audio file. Play and move sounds still work.

## Credits

The unmodified [Stockfish.js 19 Lite single-threaded engine](https://github.com/nmrugg/stockfish.js/releases/tag/v19.0.1) runs in a separate worker. Its [corresponding source and build instructions](https://github.com/nmrugg/stockfish.js/tree/0d5dd7944f88c817c07a26bc4fb1905d5f9c46d6) and [source download](https://github.com/nmrugg/stockfish.js/archive/0d5dd7944f88c817c07a26bc4fb1905d5f9c46d6.zip) are available under the GNU GPL.

See [third-party notices](THIRD_PARTY_NOTICES.txt) for Stockfish, chess.js, Lichess puzzles and the embedded fonts. Those licenses apply to their respective components. No separate license is granted here for the original game or artwork.
