🗃️ Python SQLite CRUD Application

A simple menu-driven CRUD (Create, Read, Update, Delete) application built using Python and SQLite3.

This project demonstrates how to perform basic database operations through a command-line interface using Python’s built-in sqlite3 module.

🚀 Features

✅ Insert Records — Add new user data (Name, Age, Gender, Address, Contact, Mail).

📋 Fetch Records — Display all existing records from the database.

✏️ Update Records — Update selected fields for any record by entering its ID.

🗑️ Delete Records — Delete a specific record by ID.

🧩 SQLite Database — No external server required, data is stored locally.

🧰 Technologies Used

Python 3.x

SQLite3 (built-in database module)

⚙️ Setup Instructions

1️⃣ Install Required Library

Although sqlite3 is included with Python, you can optionally install a lightweight helper package:

pip install db-sqlite3

2️⃣ Save the Code

Save the above Python code in a file named app.py.

3️⃣ Run the Application

Execute the program in your terminal or command prompt:

python app.py

🧮 Menu Options

When you run the application, the following menu appears:

1) Insert Record

2) Fetch Record

3) Update Record

4) Delete Record


👉 Choose the operation by entering the corresponding number.

🗂️ Database Structure

The database file is automatically created as sqlitedatabase.db when the program runs.

It contains a single table named datas with the following columns:

```
Field Name	Type	Description
id	INTEGER (Primary Key)	Auto-incremented unique ID
name	TEXT	User's name
age	INTEGER	User's age
gender	TEXT	Gender of the user
address	TEXT	User’s address
contact	TEXT	Contact number
mail	TEXT	Email address

```
📊 Example Output

```
Insertion:

Enter Your Name: Jyothi
Enter Your Age: 21
Enter Your Gender: Female
Enter Your Address: Coimbatore
Enter Your Contact: 9876543210
Enter Your Mail: jyothi@gmail.com

Record Added Successfully

````

```
Fetch Records:

List of Records
---------------
(1, 'Jyothi', 21, 'Female', 'Coimbatore', '9876543210', 'jyothi@gmail.com')

```

🧑‍💻 Author

NAME:Jyothi Madesh

📧 EMAIL ID:jyothimadesh00@gmail.com

💻 Project Type: Python + SQLite CRUD Application

🏁 License

This project is open-source and free to use for learning or educational purposes.