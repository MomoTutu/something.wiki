```
class Solution {
    static boolean[][] v;
    public boolean exist(char[][] board, String word) {
        v = new boolean[board.length][board[0].length];
        boolean res = false;
        for (int i = 0; i < board.length; i++) {
            for (int j = 0; j< board[0].length; j++) {
                if (search(board, word, 0, i, j)) {
                    return true;
                }
            }
        }
        return res;
    }
    
    private boolean search(char[][] board, String word, int index, int row, int col) {
        if (index == word.length()) {
            return true;
        }
        if (row < 0 || row >= board.length || col < 0 || col>= board[row].length|| word.charAt(index) != board[row][col] || v[row][col]) {
            return false;
        }
        v[row][col] = true;
        if (search(board, word, index+1, row-1, col)||
           search(board, word, index+1, row, col-1) ||
           search(board, word, index+1, row+1, col) ||
           search(board, word, index+1, row, col+1)) {
            return true;
        }
        v[row][col] =false;
        return false;
    }
}
```