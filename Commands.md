# Some useful commands:

## Frontend:
* _npm install_ - to install deps
* _npm start_ - to start react

## Backend:
Make sure You are in \backend directory.
* _pip install -r requirements.txt_ - install requirements packages
* _python manage.py runserver_ - start Django service

## Runnig Backend in Docker:
* docker compose up - runs the backend app
* docker compose run --rm backend sh -c "python manage.py test" - it allows to run unittests

## MongoDB shell:
* docker exec -it mongo mongosh --username yourusername - start MongoDB shell, afterwards you must pass password
* show dbs - show all databases
* use databasename - change to passed database
* show collections - show all collections of currently selected database
* db.collectionname.find() - show entries od passed collection
* db.collectionname.drop() - delete collection

## Troubleshooting:
