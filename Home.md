Welcome to the Experiment wiki!
package com.company.tree;

import java.util.ArrayList;
import java.util.List;
import java.util.Stack;

public class CustomTree {


    public static List<Integer> preOrderTraversal(Node root) {
        List<Integer> response = new ArrayList<>();
        Stack<Node> s = new Stack<>();
        if (root == null) {
            return null;
        } else {
            s.push(root);
        }
        while (!s.isEmpty()) {
            Node temp = s.pop();
            response.add(temp.data);
            if (temp.right != null) {
                s.push(temp.right);
            }
            if (temp.left != null) {
                s.push(temp.left);
            }
        }
        return response;
    }

    public static List<Integer> postOrderTraversal(Node root) {
        Node prev = null;
        Node current = null;
        List<Integer> response = new ArrayList<>();
        Stack<Node> s = new Stack<>();
        if (root == null) {
            return null;
        } else {
            s.push(root);
        }
        while (!s.isEmpty()) {
            current = s.peek();
            if (prev == null || prev.left == current || prev.right == current) {
                if (current.left != null) {
                    s.push(current.left);
                } else if (current.right != null) {
                    s.push(current.right);
                }
            } else if (prev == current.left) {
                if (current.right != null) {
                    s.push(current.right);
                }
            } else {
                response.add(s.pop().data);
            }
            prev = current;
        }

        return response;
    }

    public static List<Integer> inOrderTraversal(Node root) {
        List<Integer> response = new ArrayList<>();
        Stack<Node> s = new Stack<>();
        Node current = null;
        boolean isDone = false;
        if (root == null) {
            return null;
        }
        current = root;
        while (!isDone) {
            if (current != null) {
                s.push(current);
                current = current.left;
            } else if (s.isEmpty()) {
                isDone = true;
            } else {
                current = s.pop();
                response.add(current.data);
                current = current.right;
            }
        }
        return response;
    }

    public static Node insert(Node node, Integer nodeData) {
        if (node == null) {
            node = new Node(nodeData);
        } else if (node.data > nodeData) {
            node.left = insert(node.left, nodeData);
        } else {
            node.right = insert(node.right, nodeData);
        }
        return node;
    }


    public static Node deleteNode(Node root, int data) {
        if (root == null) {
            return null;
        }
        if (root.data > data) {
            root.left = deleteNode(root.left, data);
        } else if (root.data < data) {
            root.right = deleteNode(root.right, data);
        } else {
            if (root.left == null && root.right == null) {
                root = null;
            } else if (root.left != null && root.right == null) {
                root = root.left;
            } else if (root.left == null && root.right != null) {
                root = root.right;
            } else {
                Node node = findMinimum(root.right);
                root.data = node.data;
                root.right = deleteNode(root.right, node.data);
            }
        }
        return root;
    }

    private static Node findMinimum(Node node) {
        if (node.left == null)
            return node;
        else
            return findMinimum(node.left);
    }

    public static class Node {

        public Node(Integer data) {
            this.data = data;
        }

        Integer data;
        Node left = null;
        Node right = null;
    }
}
/*

*/
package com.company.coin;

import java.util.Arrays;

public class CoinProblem {

    private static int [] value = new int[11];
    private static int [] sum = new int[11];
    private static boolean [] ready = new boolean[11];
    private static int count = 0;
    public static void main(String [] args){

        /*int N  = 11;
        int coins [] = new int[]{4,3,1};
        int val[] = new int[N];
        int first[] = new int[N];
        val[0] = 0;
        for(int i=1; i<N; i++){
            val[i]  = Integer.MAX_VALUE;
            for (int coin: coins) {
                if(i-coin >=0 && val[i-coin]+1 < val[i]){
                 val[i] = val[i-coin]+1;
                 first[i] = coin;
                }
            }
        }

        Arrays.stream(val).forEach(a-> System.out.print(a + " "));
        System.out.println("");
        Arrays.stream(first).forEach( b-> System.out.print(b + " "));*/


      /*  System.out.println(getminimumCount(10));
        Arrays.stream(value).forEach(element-> System.out.print(element + " "));
        for (boolean val: ready) {
            System.out.print(val + " ");
        }*/

        System.out.println(getCount(4));
        Arrays.stream(sum).forEach(element-> System.out.print(element + " "));
    }

    public static float getminimumCount(int x){

        int [] coins = {4,1,3};
        float count = Float.POSITIVE_INFINITY;
        if (x<0)
            return Float.POSITIVE_INFINITY;
        if(x==0)
            return 0;

        if(ready[x] == true){
            return value[x];
        }

        for (int coin : coins) {
                count = Math.min(count, getminimumCount(x-coin)+1);
        }
        value[x] = (int) count;
        ready[x] = true;
        return count;

    }

    public static int getCount(int x) {
        int[] coins = {4, 1, 3};
        if (x >= 0) {
            if (x == 0) {
                return count++;
            }
            for (int coin : coins) {
                getCount(x - coin);
            }
            sum[x] = count;
        }
        return count;
    }
}

/*
package com.company.nqueen;

public class QueenProblem {


    public static final int N = 4;
    public static  int count = 0;
    public static int []column = new int[4];
    public static int []diagnol1 = new int[6];
    public static int []diagnol2 = new int[6];
    public static int[][] chess = new int[N][N];
    public static void main(String[] args){

        nQueen(0);
        System.out.println(count);
    }

    public static void nQueen(int row){

        if(row==N-1){
            count++;
            printMatrix(chess);
        }else{
            for (int i=0;i<N;i++){
                if(column[i] == 1 || diagnol1[i+row]==1 || diagnol2[Math.abs(i-row)]==1)
                    continue;
                    column[i] = 1;
                    diagnol1[i+row] = 1;
                    diagnol2[Math.abs(i-row)] = 1;
                    chess[row][i] = 1;
                    nQueen(row+1);
                    chess[row][i] = 0;
                    column[i] = 0;
                    diagnol1[i+row] = 0;
                    diagnol2[Math.abs(i-row)] = 0;

                }
            }
    }

    static void printMatrix(int [][] arr){

        for (int i=0;i<N;i++){
            for (int j=0;j<N;j++){
                System.out.print(arr[i][j] + " ");
            }
            System.out.println("");
        }
    }

}

*/





