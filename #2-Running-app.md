## To run app first you have to make all nesesery database migrations
```bash
python manage.py makemigrations
python manage.py migrate
```
### It should add all nesesery database tables and fields
## You also need to have your special account
```bash
python manage.py createsuperuser
```
### Give all required info (email is optional)
## Finally you are able to fully run app
```bash
python manage.py runserver
```
### App should be open at localhost 
`http://127.0.0.1:8000/`
## Have fun using our app!