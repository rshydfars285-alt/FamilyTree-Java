# FamilyTree-Java
Family Tree using Java

import java.util.ArrayList;
import java.util.List;

class Person {
    String name;
    List<Person> children;

    public Person(String name) {
        this.name = name;
        children = new ArrayList<>();
    }

    // Add child
    public void addChild(Person child) {
        children.add(child);
    }

    // Print family tree
    public void printTree(int level) {
        for (int i = 0; i < level; i++) {
            System.out.print("   ");
        }

        System.out.println("|-- " + name);

        for (Person child : children) {
            child.printTree(level + 1);
        }
    }
}

public class FamilyTree {

    public static void main(String[] args) {

        // Create family members
        Person grandfather = new Person("Grandfather");

        Person father = new Person("Father");
        Person uncle = new Person("Uncle");

        Person child1 = new Person("Rashid");
        Person child2 = new Person("Ahmed");
        Person cousin = new Person("Ali");

        // Build family tree
        grandfather.addChild(father);
        grandfather.addChild(uncle);

        father.addChild(child1);
        father.addChild(child2);

        uncle.addChild(cousin);

        // Display family tree
        System.out.println("===== FAMILY TREE =====");

        grandfather.printTree(0);
    }
}
