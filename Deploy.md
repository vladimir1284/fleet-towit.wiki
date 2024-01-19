# Database server
For the database we will be using postgresql on a docker image.

## Docker installation
It is important to install docker from [this instructions](https://docs.docker.com/engine/install/ubuntu/) and not from **snap** in order to be able to persist data.

## Postgresql configuration
We use the following command:
```
sudo docker run --rm -v /var/lib/postgresql/data:/var/lib/postgresql/data -p 5432:5432 --name postgres -e POSTGRES_PASSWORD=[MyPassword] -d postgres
```

In this way, the data will persist in the host machine directory `/var/lib/postgresql/data`.

In order to allow remote connections, the `/var/lib/postgresql/data/pg_hba.conf` file must be edited as explained [here](https://medium.com/@vinjenks/dockerized-local-postgres-and-scram-authentication-a-quick-fix-21c432951bd) to be :
```
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     scram-sha-256
# IPv4 local connections:
host    all             all             127.0.0.1/32            scram-sha-256
# IPv6 local connections:
host    all             all             ::1/128                 scram-sha-256
# Allow replication connections from localhost, by a user with the
# replication privilege.
local   replication     all                                     scram-sha-256
host    replication     all             127.0.0.1/32            scram-sha-256
host    replication     all             ::1/128                 scram-sha-256
```
## Data migration
We make our first migration and seeding with the following command:

`npx prisma migrate dev`

The seeding is vital for having an initial **admin** company and a user of this company in order to be able to login into the site. Then, that user can create companies and other users.

# PM2 and Nginx
The application needs to be served by HTTPS as a requirement of the [Auth.js](https://authjs.dev/) library. Nginx plays a great role for this setup.

```
pm2 start index.js --name fleet -- --port 3000 
```
