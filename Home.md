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




