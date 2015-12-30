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
* Player creates separate thread for engine searching, keeps watching input.
* final implementation:
   * Windows 64bit - for optimum bitboard implementation
   * Launch4j - wrap .jar file into .exe to use with any chess GUI
   * java 8.x - for unsigned long integer support
   * bundled with [Chess Arena](http://www.playwitharena.com/)