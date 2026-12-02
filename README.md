# Ex02 Django ORM Web Application
## Name: Adithya RN
## Reference No.: 26002545
## Date:24/11/2026

## AIM
HEAD
To develop a Django application to store and retrieve data from a Car Inventory Database using Object Relational Mapping(ORM).
=======
To develop a Django Application to store and retrieve data from a E-Commerce Website Database for Amazon or Flipkart using Object Relational Mapping(ORM).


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
from django.db import models


class BlinkitProduct(models.Model):
    product_name = models.CharField(max_length=150)
    category = models.CharField(max_length=100)
    brand = models.CharField(max_length=100)
    weight_or_quantity = models.CharField(max_length=50)
    price = models.DecimalField(max_digits=8, decimal_places=2)
    in_stock = models.BooleanField(default=True)

    class Meta:
        verbose_name = "Blinkit Product"
        verbose_name_plural = "Blinkit Products"

    def __str__(self):
        return f"{self.brand} - {self.product_name} ({self.weight_or_quantity})"
```


## OUTPUT
<img width="1368" height="622" alt="Screenshot 2026-12-02 235623" src="https://github.com/user-attachments/assets/a681465f-b444-4c52-b02e-dea4334a8f6b" />




## RESULT
HEAD
Thus the program for creating car inventory database database using ORM hass been executed successfully
=======
Thus the program for creating E-commerce website database using ORM hass been executed successfully
