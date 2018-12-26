```
class Solution {
    static boolean [][] v;
    public List<String> findWords(char[][] board, String[] words) {
        
        v = new boolean[board.length][board[0].length];
        Trie trie = new Trie();
        for (String word : words ) {
            trie.insert(word);
        }
        List<String> res = new ArrayList<>();
        for (int i = 0 ; i < board.length; i ++ ){
            for (int j = 0; j < board[0].length; j++) {
                search(board, v, Character.toString(board[i][j]), i, j, trie, res);
            }
        }
        Set<String> hs = new HashSet<>(res);
        res.clear();
        res.addAll(hs);
        return res;
    }
    
    public void search(char[][] board, boolean[][] v, String word, int row, int col, Trie trie, List<String> res) {
       
        if (trie == null ||
            row < 0 || row >= board.length || col < 0 
            || col >= board[row].length || v[row][col] || trie.children == null || trie.children[board[row][col] -'a'] == null) {
            return;
        }
        int idx = board[row][col]-'a';
        if (trie.children[idx].end) {
            res.add(word);
        }
        v[row][col] = true;
        if (row-1 >= 0)
            search(board, v, word+board[row-1][col], row-1, col, trie.children[idx], res);
        if (col-1 >= 0)
            search(board, v, word+board[row][col-1], row, col-1, trie.children[idx], res);
        if (row +1 < board.length)
            search(board, v, word+board[row+1][col], row+1, col, trie.children[idx], res);
        if (col + 1< board[0].length)
            search(board, v, word+board[row][col+1], row, col+1, trie.children[idx], res);
        
        v[row][col]= false;
                
    }
    
    class Trie {

        private Trie[] children;
        private boolean end;
        /** Initialize your data structure here. */
        public Trie() {
            end = false;
        }

        /** Inserts a word into the trie. */
        public void insert(String word) {
            Trie curr = this;
            for (int i = 0 ; i < word.length() ; i++ ) {
                if (curr.children == null) {
                    curr.children = new Trie[26];
                }
                if (curr.children[word.charAt(i)-'a'] == null) {
                    curr.children[word.charAt(i)-'a'] = new Trie();
                }
                curr = curr.children[word.charAt(i)-'a'];
            }
            curr.end = true;
        }

        /** Returns if the word is in the trie. */
        public boolean search(String word) {

            Trie curr = this;
            for (int i = 0; i < word.length(); i++) {
                if (curr.children == null || curr.children[word.charAt(i)-'a'] == null) {
                    return false;
                }
                curr = curr.children[word.charAt(i)-'a'];
            }
            return curr.end;
        }

        /** Returns if there is any word in the trie that starts with the given prefix. */
        public boolean startsWith(String prefix) {
            Trie curr = this;
            for (int i = 0; i < prefix.length(); i++) {
                if (curr.children == null || curr.children[prefix.charAt(i)-'a'] == null) {
                    return false;
                }
                curr = curr.children[prefix.charAt(i)-'a'];
            }
            return true;
        }
    }
}
```