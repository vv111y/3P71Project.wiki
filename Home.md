####PLAN
* Will: enough to run engine in gui: main, uci
* Nick: 

####TODO Nick
- [ ] code
   - [ ] BoardNode
      - [ ] create children
      - [ ] comment
   - [ ] SearchTree
      - [ ] convert pseudocode
      - [ ] comment
- [ ] review
   - [ ] Class MoveList
      - [ ] math 
   - [ ] makeMove, makeMoveEP, makeMoveCastle in Class Board
      - [ ] math


- [ ] breakdown
   - [ ] search eval
      - [ ] iterative deepening (OPTIONAL)
      - [ ] transposition tables (OPTIONAL)
         - [ ] zobrist keys (OPTIONAL)



####TODO Will
- [x] class Player: main, uci implementation
    - [x] go  
    - [x] stop
    - [x] position
    - [x] newgame
    - [x] isReady
    - [ ] ~~setOptions?~~
- [ ] class Thinker
    - [x] constructor, init engine
    - [ ] run method. Main engine code starts here
    - [ ] timer. (other search options?)
    - [ ] ~~bestMove. returns the best move available~~
- [ ] DEBUG
    - [ ] perft in player class. use console
    - [ ] games on arena
- [ ] Report


---
####NOTES
* UCI not case-sensitive
* Player creates separate thread (object thinker) for engine searching, keeps watching input.
* All output: use System.out.println
* final implementation:
   * Windows 64bit - for optimum bitboard implementation
   * Launch4j - wrap .jar file into .exe to use with any chess GUI
   * java 8.x - for unsigned long integer support
   * bundled with [Chess Arena](http://www.playwitharena.com/)



---
#####Nick TODO DONE
- [ ] breakdown
   - [x] board rep.
   - [x] generating moves
      - [x] pawns 
         - [x] en passant
         - [x] promotions
      - [x] sliding pieces
         - [x] bishops
         - [x] rooks
         - [x] queens
      - [x] knights
      - [x] king
         - [x] castling
      - [x] white/black differences
   - [ ] search eval
      - [x] minimax + alpha-beta _(needs to be typed)_
      - [x] heuristic function