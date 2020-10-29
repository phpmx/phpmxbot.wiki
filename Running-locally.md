To make things easier for everyone, this project is setup to use `docker-compose`. After the setup steps are completed, the project can started easily by running:

```
docker-compose up
```

Once the servers are running, 2 ports are exposed:

- [8080](http://localhost:8080): The PHP development server
- [4040](http://localhost:4040): [ngrok](https://ngrok.com) inspector

If you prefer to run the server in the background, just do

```
docker-compose up -d
```
