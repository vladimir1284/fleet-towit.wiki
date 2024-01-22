# Database server
For the database we will be using postgresql on a docker image.

## Docker installation
It is important to install docker from [this instructions](https://docs.docker.com/engine/install/ubuntu/) and not from **snap** in order to be able to persist data.

## Postgresql configuration
We use the following command:
```
sudo docker run -v /var/lib/postgresql/data:/var/lib/postgresql/data -p 5432:5432 --restart=always --name postgres -e POSTGRES_PASSWORD=[MyPassword] -d postgres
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
### Installing PgAdmin 4
We must follow [this tutorial](https://medium.com/@marvinjungre/get-postgresql-and-pgadmin-4-up-and-running-with-docker-4a8d81048aea) for setting up PgAdmin 4 to manage the database.
The execution line is:
```
sudo docker run --restart=always --name pgadmin-container -p 5050:80 -e PGADMIN_DEFAULT_EMAIL=vladimir.rdguez@gmail.com -e PGADMIN_DEFAULT_PASSWORD=[MyPassword] -d dpage/pgadmin4

```
We also need to configure a reverse proxy for this service as:

```
# /etc/nginx/sites-available/pgadmin
server {
    server_name  pgadmin.crabdance.com;
    index index.html index.htm;
    access_log /var/log/nginx/nodeapp.log;
    error_log  /var/log/nginx/nodeapp-error.log error;

    location / {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Host $http_host;
        proxy_pass http://127.0.0.1:5050;
        proxy_redirect off;
    }
}

```

We need to configure the SSL certificate as explained [here](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-22-04).

In order to access the database, the IP address of the postgres container should be queried as follows:
```
sudo docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' postgres
```

## Building the code
We need to clone the repo, install the dependencies and build. 
```
git clone https://github.com/vladimir1284/fleet-towit
cd fleet-towit
pnpm install
pnpm dev
```
Finally we run the dev server to make sure that everything is ok.

## Data migration
We make our first migration and seeding with the following command:

`npx prisma migrate dev`

The seeding is vital for having an initial **admin** company and a user of this company in order to be able to login into the site. Then, that user can create companies and other users.

# Node.js Server
[PM2](https://pm2.keymetrics.io/docs/usage/quick-start/) serves the application using Node.js. The configuration file is:

```
// /home/vladimir/ecosystem.config.js
module.exports = {
  apps : [{
    name   : "fleet",
    script : "./fleet-towit/build/index.js",
    env: {
          "DATABASE_URL": "postgresql://[DB_USER]:[DB_PASSWORD]@localhost:5432/fleet",
        },
   port: 3000
  }]
}

```
Then we can start the service with:
```
pm2 start
```
The application needs to be served by HTTPS as a requirement of the [Auth.js](https://authjs.dev/) library. Nginx plays a great role for this setup. The nginx configuration file is:

```
# /etc/nginx/sites-available/fleet
server {
    server_name  fleet.crabdance.com;
    index index.html index.htm;
    access_log /var/log/nginx/nodeapp.log;
    error_log  /var/log/nginx/nodeapp-error.log error;

    location / {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Host $http_host;
        proxy_pass http://127.0.0.1:3000;
        proxy_redirect off;
    }
}

```

We need to configure the SSL certificate as explained [here](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-22-04).

# Data Storage
[MinIO](https://min.io/) is an open source distributed object storage server S3 compatible.We run MinIO using docker as explained [here](https://github.com/minio/minio/blob/master/docs/docker/README.md), with the following line:

```
sudo docker run -d  -p 9000:9000   -p 9001:9001   --name minio1   -v ~/minio/data:/data   -e "MINIO_ROOT_USER=[USER]"   -e "MINIO_ROOT_PASSWORD=[PASSWORD]"   quay.io/minio/minio server /data --console-address ":9001"
```
The following configuration allows access to the api from outside and serves statics files.

```
# /etc/nginx/sites-available/minio
upstream minio_s3 {
   least_conn;
   server localhost:9000;
}

server {
   listen  [::]:80;
   server_name   minios3.crabdance.com;

   # Allow special characters in headers
   ignore_invalid_headers off;
   # Allow any size file to be uploaded.
   # Set to a value such as 1000m; to restrict file size to a specific value
   client_max_body_size 0;
   # Disable buffering
   proxy_buffering off;
   proxy_request_buffering off;

   location / {
      proxy_set_header Host $http_host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;

      proxy_connect_timeout 300;
      # Default is HTTP/1, keepalive is only enabled in HTTP/1.1
      proxy_http_version 1.1;
      proxy_set_header Connection "";
      chunked_transfer_encoding off;

      proxy_pass http://minio_s3; # This uses the upstream directive definition to load balance
   }
}
```
For the MinIO Console Web GUI we used:
```
# /etc/nginx/sites-available/minio_ui 
server {
    server_name  minioui.strangled.net;
    index index.html index.htm;
    access_log /var/log/nginx/nodeapp.log;
    error_log  /var/log/nginx/nodeapp-error.log error;

    location / {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Host $http_host;
        proxy_pass http://127.0.0.1:9001;
        proxy_redirect off;
    }
}
```
We need to configure the SSL certificate, for both sites, as explained [here](https://www.digitalocean.com/community/tutorials/how-to-secure-nginx-with-let-s-encrypt-on-ubuntu-22-04).
