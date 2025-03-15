## To create this app we have used Gemini API
### So you have to get your own Gemini API key from here `https://ai.google.dev/`
### Save it in root directory in `.env` file  ```API_KEY="your_key"```
___
## To run app first you have to make all necessary database migrations
```bash
python manage.py makemigrations
python manage.py migrate
```
### It should add all necessary database tables and fields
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
