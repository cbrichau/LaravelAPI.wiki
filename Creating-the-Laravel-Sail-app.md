1. Get the prerequisites (Windows): [Docker Desktop](https://docs.docker.com/desktop/install/windows-install/), [Ubuntu 20.04](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-10#1-overview).

2. Create the new LaravelAPI repository on GitHub, then clone it locally.

Use the Ubuntu/WSL terminal for the next commands.

3. Move into the repo with `cd /mnt/c/.../LaravelAPI`.

4. Install Laravel with `sudo curl -s "https://laravel.build/app?with=mysql" | bash`.

5. Move into the project with `cd app`.

6. Launch the containers with `./vendor/bin/sail up -d`.

7. Open http://localhost/. You can now see the Laravel app running on PHP 8.1, its built-in server, and MySQL 8.

8. Add a phpMyAdmin service in `/app/docker-compose.yml`:

```yaml
  phpmyadmin:
   image: 'phpmyadmin:latest'
   ports:
     - 8080:80
   networks:
     - sail
   environment:
     PMA_HOST: '${DB_CONNECTION}'
     PMA_PORT: '${DB_PORT}'
     PMA_USER: '${DB_USERNAME}'
     PMA_PASSWORD: '${DB_PASSWORD}'
```

9. Run `./vendor/bin/sail up -d` again.

10. Open http://localhost:8080/. You can now access the database in the browser.