# Chess opening trainer

Learn and drill chess openings in the browser.

- **Learn**: step through each line with a short note on why each move is played.
- **Drill**: play your repertoire from memory against an opponent that picks moves roughly as often as club players do. Lines you get wrong come up more often.
- **Play on**: after the book ends, finish the game against a human-like Stockfish bot (five levels).
- **Review**: Stockfish checks your game and shows your accuracy and biggest mistakes.

Openings: Italian Game, London System, Queen's Gambit (White); Caro-Kann, Scandinavian, Slav, Queen's Gambit Declined (Black).

Progress is saved in your browser (localStorage).

## Files

- `index.html`: the whole app (board, opening data, logic)
- `sf.js`, `sf.wasm`: Stockfish 19 lite (single-threaded) for the bot and game review

## Credits

Stockfish 19 via stockfish.js (GPL-3.0) · chessground board by Lichess (GPL-3.0) · chess.js (BSD-2) · cburnett pieces (CC BY-SA 3.0)
