# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM
 <!DOCTYPE html>
<html>
<head>
    <title>Student Form</title>
</head>
<body>

    <h1>
        {% if student %}
            Update Student
        {% else %}
            Add Student
        {% endif %}
    </h1>

    <form method="POST">
        {% csrf_token %}

        <label>Name:</label>
        <input type="text" name="name"
               value="{{ student.name|default:'' }}" required>
        <br><br>

        <label>Email:</label>
        <input type="email" name="email"
               value="{{ student.email|default:'' }}" required>
        <br><br>

        <button type="submit">Save Student</button>
    </form>

    <br>
    <a href="{% url 'student_list' %}">Back to Student List</a>

</body>
</html>






## OUTPUT
<img width="859" height="806" alt="Screenshot 2026-12-07 180014" src="https://github.com/user-attachments/assets/4ad5d3bb-9412-40a9-b40c-8619041de176" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


