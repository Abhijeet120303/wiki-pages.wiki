# In java String has create in 3 ways
1) String
2) String Builder
3) String Buffer

***
## 1) String

- In Java a string is an object that represents a sequence of characters.
- The String class in Java is part of the java.lang package and provides a wide range of methods for manipulating and working with strings. 
- Strings in Java are immutable, meaning that once a string object is created, its value cannot be changed.

- String str="Abhijeet";
str.append("Nirphal);

- In above example .append() Method is time consuming because of str varaible point to the "Abhijeet" and the time of .append("") time it will create new object.

## 2) String Builder
- In Java, the StringBuilder class is a part of the java.lang package and is used to create and manipulate mutable sequences of characters.
- Unlike the String class, which represents immutable strings (strings that cannot be changed once created), StringBuilder allows you to modify the contents of the string without creating a new object.

- The primary advantage of using StringBuilder is improved performance when dealing with frequent string manipulations.
-  Since strings are immutable in Java, concatenating or modifying them using the + operator or concat method creates new objects, leading to unnecessary memory allocations.


## 3) String Buffer
- In Java, the StringBuffer class is another mutable alternative to the String class.

- Like StringBuilder, StringBuffer allows you to modify the contents of a string without creating a new object. 

- The key difference between StringBuilder and StringBuffer is that StringBuffer is thread-safe, meaning it is designed to be used in multithreaded environments without the need for external synchronization.

# Difference between String, String builder and string buffer
<b>1) Objects</b>
- String is immutable
- String builder is mutable
- String buffer is mutable

<b>2) Performance</b>
- String is slow
- String buffer is fast as compared to string
- String builder is fast as compared to string and string buffer

<b>3) Use</b>
- String is used when data are not change
- String builder and String buffer is used when data is frequently change