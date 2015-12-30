####PLAN
* Will: enough to run engine in gui: main, uci
* Nick: 

####TODO Nick
- [ ] breakdown
   - [x] board rep.
   - [ ] generating moves
      - [x] pawns 
         - [x] en passant
         - [x] promotions
      - [x] sliding pieces
         - [x] bishops
         - [x] rooks
         - [x] queens
      - [ ] knights _(just needs to be typed)_
      - [ ] king _(just needs to be typed)_
         - [ ] castling
      - [ ] white/black differences _(just needs to be typed)_
   - [ ] search eval
      - [ ] minimax + alpha-beta
      - [ ] iterative deepening
      - [ ] heuristic function
      - [ ] transposition tables
         - [ ] zobrist keys

####TODO Will
- [ ] main, class Player
- [ ] class Thinker
    - [ ] constructor, init engine
    - [ ] run method. Main engine code starts here
    - [ ] bestMove. returns the best move available
- [ ] class UCI
    - [ ] go  
    - [ ] stop
    - [ ] position
    - [ ] newgame
    - [ ] isReady
    - [ ] setOptions?
        - [ ] parse rest of line

---
####NOTES
* Player creates separate thread (object thinker) for engine searching, keeps watching input.
* All output: use System.out.println
* final implementation:
   * Windows 64bit - for optimum bitboard implementation
   * Launch4j - wrap .jar file into .exe to use with any chess GUI
   * java 8.x - for unsigned long integer support
   * bundled with [Chess Arena](http://www.playwitharena.com/)