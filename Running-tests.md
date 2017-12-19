## If you locally run project in docker then you can do this:

```
docker-compose -f docker-compose_local.yml up -d 
# first command will build and run container BFA_local
docker exec -it BFA_local python manage.py test
# second command will run tests inside of this container
```

## From other side if you don't use docker and just run project on your local machine:
```
pip install requirements_local.txt
python manage.py test
# or you can use next command to run tests. they are equal
pytest
```

See https://github.com/harvard-vpal/bridge-adaptivity/pull/68