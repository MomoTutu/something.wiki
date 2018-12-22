```
class Solution {
    public boolean exist(char[][] board, String word) {
        res = false;
        if (word.length() == 0) 
            return true;
        if (board.length > 0 && board[0].length > 0) {
            for (int i = 0 ; i < word.length() ; i++) {
                for (int row = 0 ; row < board.length; row++ ){
                    for (int col =0; col < board[0].length; col++ ) {
                        if (board[row][col] == word.charAt(i) ) {
                            
                        }
                    }
                }
            }
        } 
        return res;
    }
    
    // 1D index of 
    private List<int[]> neighbor(char[][]board, int row, int col, char letter) {
        List<int[]> ns = new ArrayList<>();
        
        if (row-1 > 0 && board[row-1][col] == letter) {
            int[] coors = new int[2];
            coors[0] = row;
            coors[1] = col;
            ns.add(coors);
        }
        if (col -1 > 0 && board[row][col-1] == letter) {
            int[] coors = new int[2];
            coors[0] = row;
            coors[1] = col-1;
            ns.add(coors);
        }
        if (row + 1 < board.length && board[row+1][col] == letter) {
            int[] coors = new int[2];
            coors[0] = row + 1;
            coors[1] = col;
            ns.add(coors);
        }
        if (col + 1 < board[0].length() &&  board[row][col+1] == letter) {
            int[] coors = new int[2];
            coors[0] = row;
            coors[1] = col+1;
            ns.add(coors);
        }
        return ns;
    }
}
```