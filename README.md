# Ex02 Django ORM Web Application
## Date:24/11/2026

## AIM
<<<<<<< HEAD
To develop a Django application to store and retrieve data from a Car Inventory Database using Object Relational Mapping(ORM).
=======
To develop a Django Application to store and retrieve data from a E-Commerce Website Database for Amazon or Flipkart using Object Relational Mapping(ORM).

>>>>>>> 49ab6c469618e41b64e073d177567e5a4b1c7ff0

## ENTITY RELATIONSHIP DIAGRAM



## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
```
model.py
from django.db import models

from django.db import models
from django.contrib import admin
# Create your models here.
class  Car(models.Model):
    name = models.CharField(max_length=100)
    model = models.CharField(max_length=100)
    year = models.IntegerField()
    price = models.DecimalField(max_digits=10, decimal_places=2)
class CarAdmin(admin.ModelAdmin):
    list_display = ('name', 'model', 'year', 'price')


model.py
from django.contrib import admin


from django.contrib import admin
from .models import Car,CarAdmin

admin.site.register(Car, CarAdmin)
```


## OUTPUT
![alt text](<Screenshot 2026-11-24 141423.png>)




## RESULT
<<<<<<< HEAD
Thus the program for creating car inventory database database using ORM hass been executed successfully
=======
Thus the program for creating E-commerce website database using ORM hass been executed successfully
>>>>>>> 49ab6c469618e41b64e073d177567e5a4b1c7ff0
