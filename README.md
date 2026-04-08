# Experiment-13

## Title
Connect backend with database and perform CRUD operations along with validations

---

## Objective
To develop a backend server using Flask and connect it with MySQL database to perform CRUD (Create, Read, Update, Delete) operations with proper validations.

---

## Technologies Used
- Python
- Flask
- MySQL
- Postman
- VS Code

---

## Database Details
- Database Name: college
- Table Name: student

### Table Structure:
| Field | Type |
|------|------|
| id   | INT (Primary Key, Auto Increment) |
| name | VARCHAR(100) |
| email| VARCHAR(100) |
| age  | INT |

---

## API Endpoints

### 1. Create Student
- Method: POST
- URL: http://127.0.0.1:5000/students

### 2. Get All Students
- Method: GET
- URL: http://127.0.0.1:5000/students

### 3. Update Student
- Method: PUT
- URL: http://127.0.0.1:5000/students/<id>

### 4. Delete Student
- Method: DELETE
- URL: http://127.0.0.1:5000/students/<id>

---

## Validations Implemented
- All fields (name, email, age) are required
- Age must be greater than 0

---

## Steps to Run the Project

1. Open project in VS Code  
2. Install dependencies:

pip install flask flask-mysqldb

3. Configure MySQL in app.py  
4. Run the server:

python app.py

5. Test APIs using Postman  

---

## Output
- Successfully performed CRUD operations
- Data stored and retrieved from MySQL database

---

## Conclusion
The experiment demonstrates how to connect a Flask backend with a MySQL database and perform CRUD operations efficiently with validation.