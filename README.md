# Data-Management-and-Basic-Analysis-System

Dataset Management and Basic Analysis System
Overview
This project is a Python-based dataset management and analysis system designed to work with numerical and categorical data. It loads data from files, performs basic statistical analysis, evaluates performance against a threshold, identifies unique categories, and generates a detailed text report.
The project demonstrates:
•	File handling (CSV and text files)
•	Basic statistics (sum, average, min, max)
•	Object-Oriented Programming (OOP)
•	Error handling
•	Report generation
________________________________________
Project Files
•	gse.py
Main program containing:
o	Functions for numerical analysis
o	DataSet class for managing and analyzing data
o	User interaction and report generation
•	Create_test_data.py
Utility script for generating test data files, including numerical, categorical, and empty files for error-handling tests.
•	report.txt
Sample output report generated after running the analysis.
________________________________________
Features
Numerical Data Analysis
•	Total number of data points
•	Sum of values
•	Average (mean)
•	Minimum and maximum values
•	Performance assessment based on a configurable threshold
Categorical Data Analysis
•	Reads categorical values from a text file
•	Identifies and counts unique categories
Additional Capabilities
•	Supports CSV and plain text numerical files
•	Handles missing, empty, or invalid files gracefully
•	Saves analysis results to a formatted report file
________________________________________
Requirements
•	Python 3.x
•	No external libraries required (uses only Python standard library)
________________________________________
How to Run
1.	Clone or download the project files.
2.	(Optional) Generate test data:
3.	python Create_test_data.py
4.	Run the main program:
5.	python gse.py
6.	Follow the on-screen prompts to:
o	Select numerical and categorical data files
o	Set a performance threshold
o	Choose a report filename
________________________________________
Sample Output
The generated report (report.txt) includes:
•	Numerical statistics summary
•	Performance assessment
•	List of unique categorical values
Example:
Total data points: 11
Average: 82.82
Performance Assessment: High Performance
Unique categories: Math, Science, English, Art, History
________________________________________
Use Cases
•	Academic assignments and practice projects
•	Learning Python file handling and OOP
•	Basic dataset exploration and reporting
Author
Busayo
License
This project is for educational purposes and can be freely modified or extended.

