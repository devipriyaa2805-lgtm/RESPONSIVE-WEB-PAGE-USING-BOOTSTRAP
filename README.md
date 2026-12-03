
## EX.NO: 08 Responsive Web Design using Bootstrap

## Date: 03-12-2026

## AIM:

To create a simplified clone of Dribbble (https://dribbble.com/) landing page.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Design a navigation bar with links: Inspiration, Find Work, Learn Design, Go Pro, Sign In, Sign Up.

### Step 5:
Add a catchy headline with a search bar.

### Step 6:
Use ```<div>``` containers for each dribbble shot thumbnail.

### Step 7:
Include designer name and likes count below each image.

### Step 8:
Include text like “Find your next design inspiration” with a button (“Join Dribbble” or “Explore”).

### Step 9:
Create a footer with your name and roll number.

### Step 10:
Publish the website in the LocalHost.

## PROGRAM :

The project is developed using Django and Bootstrap 5.

### 1. Django View (home/views.py)
```python
from django.shortcuts import render

def home(request):
    return render(request, 'index.html')
```

### 2. App URL (home/urls.py)
```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.home, name='home'),
]
```

### 3. Main URL (dribbble/urls.py)
```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('home.urls')),
]
```

### 4. HTML Program
The complete Bootstrap HTML program is available in:
[home/templates/index.html](home/templates/index.html)

## FEATURES
- Responsive navigation bar
- Hero section with headline and search bar
- Design gallery with images and likes count
- Call-to-action section
- Footer with student name and roll number
- Bootstrap 5 responsive grid and components
  
## OUTPUT:

The Dribbble Clone webpage was successfully executed in the local Django development server.

**Localhost URL:** http://127.0.0.1:8000/

# 1.
<img width="1920" height="1019" alt="output1" src="https://github.com/user-attachments/assets/4d4f2399-6ad8-40ea-b2d2-061af24d91b0" />

 # 2.
<img width="1908" height="1015" alt="output2" src="https://github.com/user-attachments/assets/2f616b83-1705-4f11-b7de-d0106ce34e63" />


## RESULT:
The Project for responsive web design in creating a clone of dribble.com is completed successfully.
