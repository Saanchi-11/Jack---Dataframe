# Jack---Dataframe
Library in JAVA for Data Manipulation and Analysis (similar to pandas in python)

Description
Jack (Java + DataFrame) is a console-based mini data analysis library inspired by Pandas DataFrame but written fully in Java.
It allows users to:
Load CSV files 📂
Display, sort, and filter tabular data 📊
Handle missing values ❓


🔹 JACK Supported Operations

1.Sort by Column values – Sort dataset rows based on values in a chosen column.
2.Delete Column – Remove a specific column from the dataset.
3.Delete Row – Remove a single row by index.
4.Delete Rows in range – Delete multiple rows within a specified index range.
5.Get Column – Fetch and display all values of a selected column.
6.Get Row – Fetch and display values of a specific row.
7.Rename Column – Change the name of a column.
8.Get Shape – Display the number of rows and columns.
9.Get Info – Show dataset info (basic structure, types, etc.).
10.Replace Column values – Replace values in a selected column with new ones.
11.Get all Column Names – Display names of all columns.
12.Get Default Head – Show the first 5 rows of the dataset.
13.Get Custom Head – Show the first n rows (user-defined).
14.Get Default Tail – Show the last 5 rows of the dataset.
15.Get Custom Tail – Show the last n rows (user-defined).
16.Generate CSV – Save/export the modified dataset into a new CSV file.
17.Detect Missing Values – Identify and display missing (null/empty) values in the dataset.


Data Structures used:

1.List of Maps (List<Map<String, Object>>): The primary data structure for storing rows of the DataFrame. Each map represents a single row, with keys as column names and values as data.

2.Set of Strings (Set<String>): A set is used to maintain a unique collection of column names. This set helps ensure that column names are unique and provides a way to track which columns are part of the Pandas.

3.ArrayList (ArrayList<T>): Used in various operations, such as maintaining a list of column names in a specific order or returning a subset of rows. The ArrayList is preferred for its dynamic size and random-access performance.

4.HashSet (HashSet<T>): Used to store column names for fast membership checks. The HashSet provides quick lookup for column names, helping ensure uniqueness.

5.HashMap (HashMap<K, V>): The HashMap is used to represent individual rows within the DataFrame. It allows efficient key-based retrieval of column values and supports dynamic insertion and removal of key-value pairs.
