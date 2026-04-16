## Film- Django movie listing app

## Features:

A simple Django web app to browse and search through a list of movies.

Inside the models.py i created name and rating these two models only.

While filtering movies by genre /action/ and /comdey/ instead of returning everything, we can use querset typ='action' and typ='comedy' for returning get movies by genre

Each movies has a name, rating, type and image.Without filling any one from this.it will not move to next page.

Image upload support with media fill handling.

Auto-generated API routes using DRF Router.

---

## API endpoint details:

\`GET /movies/\` -->List of all movies with details  

\`POST /movies/\`-->Add new movie with whole details.  

\`GET /movies/{id}/\`-->It will helps to retriving one specific movie.  

\`POST /movies/{id}/\`-->This one is use for update a movie.  

\`DELETE /movies/{id}/\`-->Delete a movie.  

\`GET /action/ \` -->It's used for retriving action genre movies only.  

\`GET/thriller/\`--->This one is used for displaying thriller movies only.

---

## Tech Stack

\- Python 3.13  
\- Django  
\- SQLite  
\- HTML/CSS  

---

## How to run:

git clone 

cd mysite

pip install django djangorestframework pillow

python manage.py migrate

python manage.py runserver

---

## Project structure:

movies/\` — model, views, serializers  

mysite/\` — project settings and URL config  

media/\` — uploaded movie images  

---

## Author:

Ajithkumar