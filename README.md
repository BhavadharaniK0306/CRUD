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
 1. models.py
from django.db import modelsclass Student(models.Model):    name = models.CharField(max_length=100)    email = models.EmailField()    def __str__(self):        return self.name



2. views.py
from django.shortcuts import render, redirect, get_object_or_404from .models import Studentdef student_list(request):    students = Student.objects.all()    return render(request, 'students/student_list.html',                  {'students': students})def student_create(request):    if request.method == 'POST':        name = request.POST['name']        email = request.POST['email']        Student.objects.create(name=name, email=email)        return redirect('student_list')    return render(request, 'students/student_form.html')def student_update(request, id):    student = get_object_or_404(Student, id=id)    if request.method == 'POST':        student.name = request.POST['name']        student.email = request.POST['email']        student.save()        return redirect('student_list')    return render(request, 'students/student_form.html',                  {'student': student})def student_delete(request, id):    student = get_object_or_404(Student, id=id)    if request.method == 'POST':        student.delete()        return redirect('student_list')    return render(request, 'students/student_confirm_delete.html',                  {'student': student})



3. students/urls.py
from django.urls import pathfrom . import viewsurlpatterns = [    path('', views.student_list, name='student_list'),    path('add/', views.student_create, name='student_create'),    path('edit/<int:id>/', views.student_update, name='student_update'),    path('delete/<int:id>/', views.student_delete, name='student_delete'),]



4. studentproject/urls.py
from django.contrib import adminfrom django.urls import path, includeurlpatterns = [    path('admin/', admin.site.urls),    path('', include('students.urls')),]





## OUTPUT
<img width="859" height="806" alt="Screenshot 2026-12-07 180014" src="https://github.com/user-attachments/assets/4ad5d3bb-9412-40a9-b40c-8619041de176" />



## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


