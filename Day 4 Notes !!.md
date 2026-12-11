---
Tutor: Milan Poudel
Date: 2026-12-03
Topics: Computer Architecture, Python, Compiler vs Interpreter, Processes, Postgres, SQL
tags:
  - DLytica-class-notes
  - "#Learning"
  - "#SQL"
  - "#postgres"
  - "#database"
---
# Links
[Batch 17 – Professional Training + Internship (W1/D4, 12/04/2026)](https://www.youtube.com/watch?v=KzTmfVjuyZk&list=PLdgUDgqP8mME&index=4)

# Lecture Notes

![[Screenshot 2026-12-04 195516.png|309]]![[Screenshot 2026-12-04 195736.png|244]]

	 First Image(screenshot):Basic computer architecture talks here. Components are CPU, RAM, Register, Cache, HardDrive/SSD. What are they and how these work with each other while we run a program such as python, and other. Begins with "Computer is made with Hardware". The diagram is of hardware with different parts and processes. Relations: CPU is directly attached to register, RAM, Cache as shown in picture. Important thing to remember: CPU is not directly attached to harddisk. Operating system is the link between harddisk and ram. The application we download are in harddrive(Chrome, VS code, python), when we open that app it remains in RAM, and that is called process. 
	 Why do we need Programming Languages?
	 The language we speak and use is not understood by computer. So basically, there is a requirement for a language that can be understood by computer so we use programming language like C++, python, etc.

# Compiler & Interpreter
	oCompiler and interpreter is in the second image. When we write a program in program such as C++ it is first compiled by g++ and then converted to an executable file and into machine code and the computer runs the code.
	Similarly, in interpreter the program such as python is run line by line. Generally, the compiled is considered fast as compared to interpreted language.


# Python
	Python is a general purpose, high-level programming language. It is used extensively in various tasks from data analysis, data engineering, machine learning, game developments, software developments and so on. It has a huge community support and supports various purposes. It has various modules, packages and resources for different tasks. Due to its high usage and popularity it is the most common utilised program for data tasks.

# Database, SQL, PostgreSQL
	Database is where data lives. For example the databases of every companies. Databases have different advantages(ACID). Database have different types. We learned about relational databases, the database in tabular form, where the information is structured in the form of rows and columns. The data is stored in the databases in tables. Eventhough, python can be used to clean, extract and explore the datas, it has certain limitations. Which is why we have the SQL(Structured Query Language). This programming language is used to query databases.

# Why SQL?
## ACID Concept
	A- Atomicity: For eg a transcaction can be success or not. It cannot be in a dual state.
	C- Consistency: The transachtion done is in numeric form only not in other which is consistent.
	I- Isolation: The transaction are isolated and not related with each other.
	D- Durability: SQL supports durability. The data is not lost or so.

	

![[Screenshot 2026-12-04 204722.png]]

# Database Architecture
	The image above is of a simple database architecture or flow. The user/ client requests the data through TCP, where the postgres server starts to search for data in RAM, if the data is in RAM then it fetches the data and returns the user through the connection(Cache Hit). If there is no data in RAM(Cache Miss), then it searches in HardDisk, then the data is loaded in RAM and at last it returns to the client.


