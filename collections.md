1.store and display array using collection

import java.util.ArrayList;



public class StudentNames {

&#x20;   public static void main(String\[] args) {



&#x20;       ArrayList<String> students = new ArrayList<>();



&#x20;       students.add("Naveen");

&#x20;       students.add("Kumar");

&#x20;       students.add("Arun");

&#x20;       students.add("Rahul");

&#x20;       students.add("Vijay");



&#x20;       System.out.println("Student Names:");



&#x20;       for(String name : students) {

&#x20;           System.out.println(name);

&#x20;       }

&#x20;   }

}

2.maximum number in a list

import java.util.ArrayList;



public class MaximumNumber {

&#x20;   public static void main(String\[] args) {



&#x20;       ArrayList<Integer> list = new ArrayList<>();



&#x20;       list.add(10);

&#x20;       list.add(45);

&#x20;       list.add(20);

&#x20;       list.add(60);

&#x20;       list.add(30);



&#x20;       int max = list.get(0);



&#x20;       for(int num : list) {

&#x20;           if(num > max) {

&#x20;               max = num;

&#x20;           }

&#x20;       }



&#x20;       System.out.println("Maximum Number = " + max);

&#x20;   }

}

3.remove duplicate value from a list

import java.util.ArrayList;

import java.util.HashSet;



public class RemoveDuplicates {

&#x20;   public static void main(String\[] args) {



&#x20;       ArrayList<Integer> list = new ArrayList<>();



&#x20;       list.add(10);

&#x20;       list.add(20);

&#x20;       list.add(10);

&#x20;       list.add(30);

&#x20;       list.add(20);



&#x20;       HashSet<Integer> set = new HashSet<>(list);



&#x20;       System.out.println("After Removing Duplicates:");

&#x20;       System.out.println(set);

&#x20;   }

}

4.reverse an integer in a list

import java.util.ArrayList;



public class ReverseList {

&#x20;   public static void main(String\[] args) {



&#x20;       ArrayList<Integer> list = new ArrayList<>();



&#x20;       list.add(10);

&#x20;       list.add(20);

&#x20;       list.add(30);

&#x20;       list.add(40);



&#x20;       System.out.println("Reversed List:");



&#x20;       for(int i = list.size()-1; i >= 0; i--) {

&#x20;           System.out.print(list.get(i) + " ");

&#x20;       }

&#x20;   }

}

5.search an element in a list

import java.util.ArrayList;

import java.util.Scanner;



public class SearchElement {

&#x20;   public static void main(String\[] args) {



&#x20;       Scanner sc = new Scanner(System.in);



&#x20;       ArrayList<Integer> list = new ArrayList<>();



&#x20;       list.add(10);

&#x20;       list.add(20);

&#x20;       list.add(30);

&#x20;       list.add(40);



&#x20;       System.out.print("Enter number to search: ");

&#x20;       int search = sc.nextInt();



&#x20;       if(list.contains(search)) {

&#x20;           System.out.println("Element Found");56

&#x20;       }

&#x20;       else {

&#x20;           System.out.println("Element Not Found");

&#x20;       }

&#x20;   }

}

6.sort name alphabetically

import java.util.ArrayList;

import java.util.Collections;



public class SortNames {

&#x20;   public static void main(String\[] args) {



&#x20;       ArrayList<String> names = new ArrayList<>();



&#x20;       names.add("Rahul");

&#x20;       names.add("Arun");

&#x20;       names.add("Vijay");

&#x20;       names.add("Bala");



&#x20;       Collections.sort(names);



&#x20;       System.out.println("Sorted Names:");

&#x20;       System.out.println(names);

&#x20;   }

}

7.count given number is even or odd 

import java.util.ArrayList;



public class EvenOddCount {

&#x20;   public static void main(String\[] args) {



&#x20;       ArrayList<Integer> list = new ArrayList<>();



&#x20;       list.add(10);

&#x20;       list.add(15);

&#x20;       list.add(20);

&#x20;       list.add(25);

&#x20;       list.add(30);



&#x20;       int even = 0;

&#x20;       int odd = 0;



&#x20;       for(int num : list) {

&#x20;           if(num % 2 == 0)

&#x20;               even++;

&#x20;           else

&#x20;               odd++;

&#x20;       }



&#x20;       System.out.println("Even Count = " + even);

&#x20;       System.out.println("Odd Count = " + odd);

&#x20;   }

}

8.merge two list 

import java.util.ArrayList;



public class MergeLists {

&#x20;   public static void main(String\[] args) {



&#x20;       ArrayList<Integer> list1 = new ArrayList<>();

&#x20;       ArrayList<Integer> list2 = new ArrayList<>();

&#x20;       ArrayList<Integer> list3 = new ArrayList<>();



&#x20;       list1.add(10);

&#x20;       list1.add(20);



&#x20;       list2.add(30);

&#x20;       list2.add(40);



&#x20;       list3.addAll(list1);

&#x20;       list3.addAll(list2);



&#x20;       System.out.println("Merged List:");

&#x20;       System.out.println(list3);

&#x20;   }

}

9.convert an array to list 

import java.util.ArrayList;



public class ArrayToList {

&#x20;   public static void main(String\[] args) {



&#x20;       int arr\[] = {10, 20, 30, 40};



&#x20;       ArrayList<Integer> list = new ArrayList<>();



&#x20;       for(int num : arr) {

&#x20;           list.add(num);

&#x20;       }



&#x20;       System.out.println("ArrayList:");

&#x20;       System.out.println(list);

&#x20;   }

}

10.find the second largest

import java.util.ArrayList;



public class SecondLargest {

&#x20;   public static void main(String\[] args) {



&#x20;       ArrayList<Integer> list = new ArrayList<>();



&#x20;       list.add(10);

&#x20;       list.add(50);

&#x20;       list.add(30);

&#x20;       list.add(80);

&#x20;       list.add(60);



&#x20;       int largest = Integer.MIN\_VALUE;

&#x20;       int secondLargest = Integer.MIN\_VALUE;



&#x20;       for(int num : list) {



&#x20;           if(num > largest) {

&#x20;               secondLargest = largest;

&#x20;               largest = num;

&#x20;           }

&#x20;           else if(num > secondLargest \&\& num != largest) {

&#x20;               secondLargest = num;

&#x20;           }

&#x20;       }



&#x20;       System.out.println("Second Largest = " + secondLargest);

&#x20;   }

}

11\. store unique element using hash

import java.util.HashSet;



public class UniqueElements {

&#x20;   public static void main(String\[] args) {



&#x20;       HashSet<Integer> set = new HashSet<>();



&#x20;       set.add(10);

&#x20;       set.add(20);

&#x20;       set.add(10);

&#x20;       set.add(30);

&#x20;       set.add(20);



&#x20;       System.out.println(set);

&#x20;   }

}

12\. convert unique character in a string

import java.util.HashSet;



public class UniqueCharacters {

&#x20;   public static void main(String\[] args) {



&#x20;       String str = "programming";



&#x20;       HashSet<Character> set = new HashSet<>();



&#x20;       for(int i=0;i<str.length();i++) {

&#x20;           set.add(str.charAt(i));

&#x20;       }



&#x20;       System.out.println("Unique Characters: " + set);

&#x20;       System.out.println("Count: " + set.size());

&#x20;   }

}

13\. find the union of two set 

import java.util.HashSet;



public class UnionSet {

&#x20;   public static void main(String\[] args) {



&#x20;       HashSet<Integer> set1 = new HashSet<>();

&#x20;       HashSet<Integer> set2 = new HashSet<>();



&#x20;       set1.add(10);

&#x20;       set1.add(20);

&#x20;       set1.add(30);



&#x20;       set2.add(20);

&#x20;       set2.add(40);

&#x20;       set2.add(50);



&#x20;       HashSet<Integer> union = new HashSet<>(set1);

&#x20;       union.addAll(set2);



&#x20;       System.out.println(union);

&#x20;   }

}

14\. find the intersection of two set 

import java.util.HashSet;



public class IntersectionSet {

&#x20;   public static void main(String\[] args) {



&#x20;       HashSet<Integer> set1 = new HashSet<>();

&#x20;       HashSet<Integer> set2 = new HashSet<>();



&#x20;       set1.add(10);

&#x20;       set1.add(20);

&#x20;       set1.add(30);



&#x20;       set2.add(20);

&#x20;       set2.add(30);

&#x20;       set2.add(40);



&#x20;       set1.retainAll(set2);



&#x20;       System.out.println(set1);

&#x20;   }

}

15\. find the difference between two set 

import java.util.HashSet;



public class DifferenceSet {

&#x20;   public static void main(String\[] args) {



&#x20;       HashSet<Integer> set1 = new HashSet<>();

&#x20;       HashSet<Integer> set2 = new HashSet<>();



&#x20;       set1.add(10);

&#x20;       set1.add(20);

&#x20;       set1.add(30);



&#x20;       set2.add(20);

&#x20;       set2.add(40);



&#x20;       set1.removeAll(set2);



&#x20;       System.out.println(set1);

&#x20;   }

}

16\. check the given set is equal

import java.util.HashSet;



public class EqualSets {

&#x20;   public static void main(String\[] args) {



&#x20;       HashSet<Integer> set1 = new HashSet<>();

&#x20;       HashSet<Integer> set2 = new HashSet<>();



&#x20;       set1.add(10);

&#x20;       set1.add(20);



&#x20;       set2.add(20);

&#x20;       set2.add(10);



&#x20;       System.out.println(set1.equals(set2));

&#x20;   }

} 

17\. sorting using treeset

import java.util.TreeSet;



public class SortTreeSet {

&#x20;   public static void main(String\[] args) {



&#x20;       TreeSet<Integer> set = new TreeSet<>();



&#x20;       set.add(50);

&#x20;       set.add(10);

&#x20;       set.add(30);

&#x20;       set.add(20);



&#x20;       System.out.println(set);

&#x20;   }

}

18\. remove element starting in a

import java.util.HashSet;

import java.util.Iterator;



public class RemoveNames {

&#x20;   public static void main(String\[] args) {



&#x20;       HashSet<String> names = new HashSet<>();



&#x20;       names.add("Arun");

&#x20;       names.add("Naveen");

&#x20;       names.add("Ajay");

&#x20;       names.add("Vijay");



&#x20;       Iterator<String> it = names.iterator();



&#x20;       while(it.hasNext()) {

&#x20;           String name = it.next();



&#x20;           if(name.startsWith("A")) {

&#x20;               it.remove();

&#x20;           }

&#x20;       }



&#x20;       System.out.println(names);

&#x20;   }

}

19\. find the duplicate element in a array using set

import java.util.HashSet;



public class DuplicateElements {

&#x20;   public static void main(String\[] args) {



&#x20;       int arr\[] = {10,20,30,20,40,10};



&#x20;       HashSet<Integer> set = new HashSet<>();



&#x20;       System.out.println("Duplicates:");



&#x20;       for(int num : arr) {



&#x20;           if(!set.add(num)) {

&#x20;               System.out.println(num);

&#x20;           }

&#x20;       }

&#x20;   }

}

20\. menu driven set program 

import java.util.HashSet;

import java.util.Scanner;



public class MenuSet {

&#x20;   public static void main(String\[] args) {



&#x20;       Scanner sc = new Scanner(System.in);

&#x20;       HashSet<Integer> set = new HashSet<>();



&#x20;       int choice;



&#x20;       do {

&#x20;           System.out.println("\\n1.Add");

&#x20;           System.out.println("2.Remove");

&#x20;           System.out.println("3.Search");

&#x20;           System.out.println("4.Display");

&#x20;           System.out.println("5.Exit");



&#x20;           choice = sc.nextInt();



&#x20;           switch(choice) {



&#x20;               case 1:

&#x20;                   System.out.print("Enter Element: ");

&#x20;                   set.add(sc.nextInt());

&#x20;                   break;



&#x20;               case 2:

&#x20;                   System.out.print("Enter Element: ");

&#x20;                   set.remove(sc.nextInt());

&#x20;                   break;



&#x20;               case 3:

&#x20;                   System.out.print("Enter Element: ");

&#x20;                   int n = sc.nextInt();



&#x20;                   if(set.contains(n))

&#x20;                       System.out.println("Found");

&#x20;                   else

&#x20;                       System.out.println("Not Found");

&#x20;                   break;



&#x20;               case 4:

&#x20;                   System.out.println(set);

&#x20;                   break;

&#x20;           }



&#x20;       } while(choice != 5);

&#x20;   }

}

21\. store student value using hash map

import java.util.HashMap;



public class StudentMarks {

&#x20;   public static void main(String\[] args) {



&#x20;       HashMap<String, Integer> marks = new HashMap<>();



&#x20;       marks.put("Naveen", 85);

&#x20;       marks.put("Arun", 90);

&#x20;       marks.put("Vijay", 78);



&#x20;       System.out.println(marks);

&#x20;   }

}

22\. display all key values in map

import java.util.HashMap;

import java.util.Map;



public class DisplayMap {

&#x20;   public static void main(String\[] args) {



&#x20;       HashMap<String, Integer> map = new HashMap<>();



&#x20;       map.put("Naveen", 85);

&#x20;       map.put("Arun", 90);

&#x20;       map.put("Vijay", 78);



&#x20;       for(Map.Entry<String, Integer> entry : map.entrySet()) {

&#x20;           System.out.println(entry.getKey() + " = " + entry.getValue());

&#x20;       }

&#x20;   }

}

23\. count word frequency using map 

import java.util.HashMap;



public class WordFrequency {

&#x20;   public static void main(String\[] args) {



&#x20;       String str = "java is easy java is powerful";



&#x20;       String words\[] = str.split(" ");



&#x20;       HashMap<String, Integer> map = new HashMap<>();



&#x20;       for(String word : words) {



&#x20;           if(map.containsKey(word)) {

&#x20;               map.put(word, map.get(word) + 1);

&#x20;           }

&#x20;           else {

&#x20;               map.put(word, 1);

&#x20;           }

&#x20;       }



&#x20;       System.out.println(map);

&#x20;   }

}

24\. find highest map in a value 

import java.util.HashMap;

import java.util.Map;



public class HighestMarks {

&#x20;   public static void main(String\[] args) {



&#x20;       HashMap<String, Integer> marks = new HashMap<>();



&#x20;       marks.put("Naveen", 85);

&#x20;       marks.put("Arun", 95);

&#x20;       marks.put("Vijay", 75);



&#x20;       String topper = "";

&#x20;       int max = 0;



&#x20;       for(Map.Entry<String, Integer> entry : marks.entrySet()) {



&#x20;           if(entry.getValue() > max) {

&#x20;               max = entry.getValue();

&#x20;               topper = entry.getKey();

&#x20;           }

&#x20;       }



&#x20;       System.out.println("Topper: " + topper);

&#x20;       System.out.println("Marks: " + max);

&#x20;   }

}

25\. check whether key exist

import java.util.HashMap;



public class KeyExists {

&#x20;   public static void main(String\[] args) {



&#x20;       HashMap<String, Integer> map = new HashMap<>();



&#x20;       map.put("Naveen", 85);

&#x20;       map.put("Arun", 90);



&#x20;       String key = "Arun";



&#x20;       if(map.containsKey(key)) {

&#x20;           System.out.println("Key Found");

&#x20;       }

&#x20;       else {

&#x20;           System.out.println("Key Not Found");

&#x20;       }

&#x20;   }

}

26\. sort key map using tree set

import java.util.TreeMap;



public class SortMapKeys {

&#x20;   public static void main(String\[] args) {



&#x20;       TreeMap<String, Integer> map = new TreeMap<>();



&#x20;       map.put("Vijay", 80);

&#x20;       map.put("Arun", 90);

&#x20;       map.put("Naveen", 85);



&#x20;       System.out.println(map);

&#x20;   }

}

27\. store employee details 

import java.util.HashMap;



public class EmployeeDetails {

&#x20;   public static void main(String\[] args) {



&#x20;       HashMap<Integer, String> emp = new HashMap<>();



&#x20;       emp.put(101, "Naveen");

&#x20;       emp.put(102, "Arun");

&#x20;       emp.put(103, "Vijay");



&#x20;       System.out.println("Employees: " + emp);



&#x20;       emp.remove(102);



&#x20;       System.out.println("After Delete: " + emp);



&#x20;       if(emp.containsKey(101)) {

&#x20;           System.out.println("Employee Found: " + emp.get(101));

&#x20;       }

&#x20;   }

}

28\. create phone book application using map

import java.util.HashMap;



public class PhoneBook {

&#x20;   public static void main(String\[] args) {



&#x20;       HashMap<String, String> phonebook = new HashMap<>();



&#x20;       phonebook.put("Naveen", "9876543210");

&#x20;       phonebook.put("Arun", "9876543211");

&#x20;       phonebook.put("Vijay", "9876543212");



&#x20;       String name = "Arun";



&#x20;       if(phonebook.containsKey(name)) {

&#x20;           System.out.println("Phone Number: " + phonebook.get(name));

&#x20;       }

&#x20;       else {

&#x20;           System.out.println("Contact Not Found");

&#x20;       }

&#x20;   }

}

29\. count character occurrence using map 

import java.util.HashMap;



public class CharacterCount {

&#x20;   public static void main(String\[] args) {



&#x20;       String str = "programming";



&#x20;       HashMap<Character, Integer> map = new HashMap<>();



&#x20;       for(int i = 0; i < str.length(); i++) {



&#x20;           char ch = str.charAt(i);



&#x20;           if(map.containsKey(ch)) {

&#x20;               map.put(ch, map.get(ch) + 1);

&#x20;           }

&#x20;           else {

&#x20;               map.put(ch, 1);

&#x20;           }

&#x20;       }



&#x20;       for(Character c : map.keySet()) {

&#x20;           System.out.println(c + " = " + map.get(c));

&#x20;       }

&#x20;   }

}

30\. create mini dictinory using map 

import java.util.HashMap;

import java.util.Scanner;



public class MiniDictionary {

&#x20;   public static void main(String\[] args) {



&#x20;       Scanner sc = new Scanner(System.in);



&#x20;       HashMap<String, String> dictionary = new HashMap<>();



&#x20;       dictionary.put("Java", "Programming Language");

&#x20;       dictionary.put("Compiler", "Converts code into machine language");

&#x20;       dictionary.put("Class", "Blueprint of an object");



&#x20;       System.out.print("Enter word: ");

&#x20;       String word = sc.nextLine();



&#x20;       if(dictionary.containsKey(word)) {

&#x20;           System.out.println(dictionary.get(word));

&#x20;       }

&#x20;       else {

&#x20;           System.out.println("Meaning not found");

&#x20;       }

&#x20;   }

}

31\. library management using map 

import java.util.HashMap;

import java.util.Scanner;



public class MiniDictionary {

&#x20;   public static void main(String\[] args) {



&#x20;       Scanner sc = new Scanner(System.in);



&#x20;       HashMap<String, String> dictionary = new HashMap<>();



&#x20;       dictionary.put("Java", "Programming Language");

&#x20;       dictionary.put("Compiler", "Converts code into machine language");

&#x20;       dictionary.put("Class", "Blueprint of an object");



&#x20;       System.out.print("Enter word: ");

&#x20;       String word = sc.nextLine();



&#x20;       if(dictionary.containsKey(word)) {

&#x20;           System.out.println(dictionary.get(word));

&#x20;       }

&#x20;       else {

&#x20;           System.out.println("Meaning not found");

&#x20;       }

&#x20;   }

}

32\. voting system using map 

import java.util.HashMap;



public class VotingSystem {

&#x20;   public static void main(String\[] args) {



&#x20;       HashMap<String,Integer> votes = new HashMap<>();



&#x20;       votes.put("Arun", 0);

&#x20;       votes.put("Vijay", 0);

&#x20;       votes.put("Naveen", 0);



&#x20;       votes.put("Arun", votes.get("Arun") + 1);

&#x20;       votes.put("Arun", votes.get("Arun") + 1);

&#x20;       votes.put("Vijay", votes.get("Vijay") + 1);



&#x20;       System.out.println("Vote Results:");

&#x20;       System.out.println(votes);

&#x20;   }

}

33.attendance system using set

import java.util.HashSet;



public class AttendanceSystem {

&#x20;   public static void main(String\[] args) {



&#x20;       HashSet<Integer> attendance = new HashSet<>();



&#x20;       attendance.add(101);

&#x20;       attendance.add(102);

&#x20;       attendance.add(103);

&#x20;       attendance.add(101);



&#x20;       System.out.println("Present Students:");

&#x20;       System.out.println(attendance);

&#x20;   }

}

34.shopping cart using list

import java.util.ArrayList;



public class ShoppingCart {

&#x20;   public static void main(String\[] args) {



&#x20;       ArrayList<Integer> prices = new ArrayList<>();



&#x20;       prices.add(100);

&#x20;       prices.add(250);

&#x20;       prices.add(300);

&#x20;       prices.add(150);



&#x20;       int total = 0;



&#x20;       for(int price : prices) {

&#x20;           total += price;

&#x20;       }



&#x20;       System.out.println("Total Bill = " + total);

&#x20;   }

}

35.students database using set+map

import java.util.\*;



class Student {

&#x20;   int id;

&#x20;   String name;



&#x20;   Student(int id, String name) {

&#x20;       this.id = id;

&#x20;       this.name = name;

&#x20;   }



&#x20;   public String toString() {

&#x20;       return id + " - " + name;

&#x20;   }

}



public class StudentDatabase {

&#x20;   public static void main(String\[] args) {



&#x20;       ArrayList<Student> studentList = new ArrayList<>();



&#x20;       studentList.add(new Student(101, "Naveen"));

&#x20;       studentList.add(new Student(102, "Arun"));

&#x20;       studentList.add(new Student(103, "Vijay"));



&#x20;       HashMap<Integer, Student> studentMap = new HashMap<>();



&#x20;       for(Student s : studentList) {

&#x20;           studentMap.put(s.id, s);

&#x20;       }



&#x20;       int searchId = 102;



&#x20;       if(studentMap.containsKey(searchId)) {

&#x20;           System.out.println("Student Found:");

&#x20;           System.out.println(studentMap.get(searchId));

&#x20;       }

&#x20;       else {

&#x20;           System.out.println("Student Not Found");

&#x20;       }

&#x20;   }

}

