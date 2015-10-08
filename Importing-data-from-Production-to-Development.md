The database used in local development is a SQLite database, whereas in production the database is MySQL. We can just import a MySQL database dump into our SQLite database. 

To move data from production to development use the Django [dumpdata][1] command.

Run an instance of the DesignSafe `django` container with a production environment config. Map in a local volume to export data to:

```
user@localhost   $ docker run -it --rm -v /path/to/datadump:/datadump \
                     --env-file designsafe.env portal_django bash
root@<container> # ./manage.py dumpdata \
                     --exclude=cmsplugin_cascade.Segmentation \
                     --exclude=contenttypes --exclude=auth.Permission \
                     > /datadump/datadump.json
root@<container> # exit
```

Then we can use the [loaddata][2] command to load `datadump.json` into our MySQL instance. We also need to [flush][3] the local database to empty all existing data. *IMPORTANT:* if you need to backup your local database do it now!

```
user@localhost   $ docker-compose up -d
user@localhost   $ cp db.sqlite3 db.sqlite3.bak
user@localhost   $ cp /path/to/datadump/datadump.json .
user@localhost   $ docker exec -it portal_django_1 bash
root@<container> # ./manage.py flush --no-initial-data
root@<container> # ./manage.py loaddata datadump.json
```


[1]: https://docs.djangoproject.com/en/1.8/ref/django-admin/#dumpdata-app-label-app-label-app-label-model
[2]: https://docs.djangoproject.com/en/1.8/ref/django-admin/#loaddata-fixture-fixture
[3]: https://docs.djangoproject.com/en/1.8/ref/django-admin/#flush