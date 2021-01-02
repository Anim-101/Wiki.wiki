# Hello, Docker - Wiki. 📓

***
## 'docker-compose' based commands:>  
* ### Python (Django) Project
* **building image:** docker-compose build
* **loading image:** docker-compose up
* **shutting down image:** docker-compose down
* **starting new application:** docker-compose exec web python manage.py startapp appname
* **creating super user:** docker-compose exec web python manage.py createsuperuser
* **migrating changes:** docker-compose exec web python manage.py makemigrations
* **applying migrations:** docker-compose exec web python manage.py  migrate