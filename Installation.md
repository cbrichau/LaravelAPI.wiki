# On Mac

1. Download the project with `git clone https://github.com/cbrichau/LaravelAPI.git`.

2. Move into the project with `cd LaravelAPI/app`.

3. Install the project's dependencies with `docker run --rm -u "$(id -u):$(id -g)" -v $(pwd):/var/www/html -w /var/www/html laravelsail/php81-composer:latest composer install --ignore-platform-reqs` [[source]](https://laravel.com/docs/9.x/sail#installing-composer-dependencies-for-existing-projects).

4. Launch the containers with `./vendor/bin/sail up -d`.

6. Set up the database with `./vendor/bin/sail artisan migrate:refresh --seed`.

7. Test the app on http://localhost/api/documentation or with `./vendor/bin/sail artisan test`.

# On Windows

1. **Prerequisites:**
   * Install [Docker Desktop](https://docs.docker.com/desktop/install/windows-install/).
   * Install [Ubuntu](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-10#1-overview) from the Microsoft Store.
   * Make sure you're running [WSL 2](https://dev.to/adityakanekar/upgrading-from-wsl1-to-wsl2-1fl9) and that [Hyper-V is enabled](https://learn.microsoft.com/fr-fr/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v).
   * Enable Ubuntu in Docker Desktop under Settings > Resources > WSL INTEGRATION.
   * Make sure Docker Desktop is running. 

1. Using GitBash, download the project with `git clone https://github.com/cbrichau/LaravelAPI.git`.

Open the Ubuntu/WSL terminal for the next commands.

2. Move into the project with `cd /mnt/c/.../LaravelAPI/app`.

3. Install the project's dependencies with `docker run --rm -u "$(id -u):$(id -g)" -v $(pwd):/var/www/html -w /var/www/html laravelsail/php81-composer:latest composer install --ignore-platform-reqs` [[source]](https://laravel.com/docs/9.x/sail#installing-composer-dependencies-for-existing-projects).

4. Open `/app/.env` in VSCode and change the line endings from CRLF to LF.

5. Launch the containers with `./vendor/bin/sail up -d`.

6. Set up the database with `./vendor/bin/sail artisan migrate:refresh --seed`.

7. Test the app on http://localhost/api/documentation or with `./vendor/bin/sail artisan test`.