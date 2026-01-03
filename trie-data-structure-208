class Node{
    Node[] arr;
    boolean isEnd;
    Node(){
        arr=new Node[26];
        isEnd=false;
    }
}
class Trie {

    Node head;

    public Trie() {
        head=new Node();
    }
    
    public void insert(String word) {
        Node tmp=head;
        char[] ch=word.toCharArray();

        for(int i=0;i<ch.length;i++){
            if(tmp.arr[ch[i]-'a']==null){
               tmp.arr[ch[i]-'a']=new Node();
            }
            tmp=tmp.arr[ch[i]-'a'];
        }
        tmp.isEnd=true;
    }
    
    public boolean search(String word) {
        Node p=head;
        for(int i=0;i<word.length();i++){
            if(p.arr[word.charAt(i)-'a']==null){
                return false;
            }
            p=p.arr[word.charAt(i)-'a'];
        }
        return p.isEnd;
    }
    
    public boolean startsWith(String prefix) {
        Node p=head;
        for(int i=0;i<prefix.length();i++){
            if(p.arr[prefix.charAt(i)-'a']==null){
                return false;
            }
            p=p.arr[prefix.charAt(i)-'a'];
        }
        return true;
    }
}

/**
 * Your Trie object will be instantiated and called as such:
 * Trie obj = new Trie();
 * obj.insert(word);
 * boolean param_2 = obj.search(word);
 * boolean param_3 = obj.startsWith(prefix);
 */
