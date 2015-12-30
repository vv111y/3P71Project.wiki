Boards
   - 12 total (6 per side, 1 for each piece type)
     * not true... many bit boards will be needed to track attack positions, avoid errors, etc. more info contained on moves page.
     * will be updated as details for other parts of engine are determined
   - long datatype (64 bits)
     * each bit represents a board square
     * 0 = top left, 63 = bottom right
     * each 1 represents a piece is present at that location

Pieces
   - white: wP, wN, wB, wR, wQ, wK
   - black: bP, bN, bB, bR, bQ, bK
      * _P = pawn_
      * _N = knight_
      * _B = bishop_
      * _R = rook_
      * _Q = queen_
      * _K = king_

Generation
   - Start with string array and have function create corresponding bitboards
   - function should take string array board representation along with all bitboards
     * or maybe bit boards should be global to class?
     * pieces in string array are converted to 1s in corresponding bitboard
       * I think logic crazy's understanding of substring is wrong, if I understand his code properly he's producing 65 bit strings where the 1 bit is off to the left by a single bit and then converting them to a long. Need to confirm though.
       * easiest way to overcome is to just pass a substring of the first 64 bits. I believe the 65th bit will always be a 0 which shouldn't effect the outcome.