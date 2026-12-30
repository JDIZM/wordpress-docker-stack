<img src="docs/logo.svg" alt="" width="96">

<sub>The logo shows your theme and your plugin, side by side in one holder.</sub>

# WordPress Docker Stack

Run WordPress on your own computer to build a theme or a plugin. One script starts the site, a database and a local email inbox, then turns on a starter theme and a starter plugin.

It is for WordPress developers who use Docker. You do not need PHP or MySQL on your computer. You can also [copy an existing site](#copy-an-existing-site) into it.

**Status:** public, and tested on macOS only. Use it for development, not to host a site.

![Docker runs WordPress, MariaDB, WP-CLI and Mailpit. The theme folder, the plugin folder and wp-content are mounted into WordPress.](docs/three-parts.svg)

## How the folders fit together

| Part | Folder | Purpose |
| --- | --- | --- |
| Stack | `compose.yaml`, `scripts/` | Runs the official WordPress image, MariaDB, WP-CLI and Mailpit. |
| Theme | `theme/` | Controls the site appearance. Includes a three-file starter theme. |
| Plugin | `plugin/` | Adds functionality. Includes a starter plugin with one REST route. |

WordPress core and the database live in Docker volumes, which are storage managed by Docker. They do not go into Git.

`wp-content/` holds third-party themes, plugins and uploads. Git ignores these files. Your own theme and plugin can stay in separate repositories.

## Start a new site

You need Git and Docker with Docker Compose. Make sure that Docker is running, and that ports 8080 and 8025 are free.

```sh
git clone https://github.com/JDIZM/wordpress-docker-stack.git
cd wordpress-docker-stack
cp .env.example .env     # optional: every value has a default
bash scripts/setup.sh
```

The script starts the containers and installs WordPress. It turns on readable page addresses, the starter theme and the starter plugin. When it finishes, it prints the addresses. The first run also downloads the Docker images. You can run the script again: it keeps the existing site.

If a port is in use, set another `WP_PORT` or `MAIL_PORT` in `.env` before the first run.

| Service | Address |
| --- | --- |
| Site | <http://localhost:8080> |
| WordPress admin | <http://localhost:8080/wp-admin/> |
| Email inbox | <http://localhost:8025> |
| Starter plugin route | <http://localhost:8080/wp-json/starter/v1/ping> |

The default admin login is `admin` with password `password`. Use these credentials only on your computer. An imported site keeps its own users and passwords.

## Use your own theme and plugin

Edit `theme/` and `plugin/` directly. WordPress reads these files on each page load.

If your code lives elsewhere, set its paths in `.env`:

```sh
THEME_DIR=../my-theme
THEME_SLUG=my-theme
PLUGIN_DIR=../my-plugin
PLUGIN_SLUG=my-plugin
```

The slug is the folder name that WordPress sees. If you change these paths, run `bash scripts/setup.sh` again to apply the mounts. An existing site keeps its active theme and plugins.

To mount additional themes or plugins, copy `compose.override.example.yaml` to `compose.override.yaml`. Edit that copy with the additional paths.

## Copy an existing site

Get a database dump, the theme, the plugins and the uploads from the source site. A database dump is a file that contains the database tables.

Set the theme paths as described above. Put third-party plugins in `wp-content/plugins/` and uploads in `wp-content/uploads/`.

Before the first start, set `WORDPRESS_TAG` and `WP_CLI_TAG` in `.env` to match the source site. Both tags must use the same PHP version.

WordPress copies its core files into a volume on the first start. Changing the image tag later changes PHP, but it does not replace those core files.

If you need to replace the core volume, first export any local database that you need to keep. Then run `bash scripts/reset.sh DELETE`. This deletes the local database as well as WordPress core.

Before you import, make sure that the dump uses the table prefix in `WP_TABLE_PREFIX`. The default is `wp_`. If the prefix differs, the script names the imported options tables so you can correct it and import again.

Run the import from this repository folder:

```sh
bash scripts/import.sh path/to/dump.sql.gz
```

The import deletes the local database, loads the dump and replaces the source site address with the local address. It preserves the imported users and active theme and plugins. It accepts plain `.sql` and gzipped dumps.

Keep dumps in `dumps/` or the repository root. Git ignores `dumps/` and root files that match `*.sql`, `*.sql.*`, `*.gz` or `*.zip`. Do not commit a dump. It can contain personal data.

Before testing email, inspect the imported mail plugins and their configuration. Mailpit catches WordPress mail, but a plugin that calls an external email service can still send to real people. Disable those plugins with `docker compose run --rm cli plugin deactivate <name>`.

## Common commands

Run these commands from the repository folder:

```sh
docker compose ps                              # list running containers
docker compose logs --tail=50 wordpress        # read WordPress and PHP logs
docker compose run --rm cli plugin list        # run a WP-CLI command
mkdir -p dumps && docker compose run --rm -T cli db export - > dumps/local.sql
docker compose stop                            # stop containers and keep data
bash scripts/reset.sh DELETE                   # delete the database and WordPress core
```

WP-CLI runs WordPress commands without a browser. The export command saves the local database to `dumps/local.sql`.

The reset command deletes the containers and their database and core volumes. It keeps `theme/`, `plugin/` and `wp-content/`.

## Run two sites at once

Use a separate copy of this repository for each site. Give each copy a unique project name and ports in `.env`:

```sh
COMPOSE_PROJECT_NAME=second-site
WP_PORT=8081
MAIL_PORT=8026
```

The project name separates the containers and volumes. The ports give each site and email inbox a different local address.

## Email and scheduled tasks

`mu-plugins/local-mail.php` sends mail from the WordPress mailer to Mailpit. Plugins that use an external email service bypass this rule. See [Copy an existing site](#copy-an-existing-site) before testing an imported site.

Scheduled tasks do not run automatically with the default local address. Inside the WordPress container, `localhost:8080` does not reach the site. Site Health reports the same issue as a loopback error.

Run due tasks from the repository folder:

```sh
docker compose run --rm cli cron event run --due-now
```

## Platform and configuration limits

WordPress requests `256M` of PHP memory by default. If a theme or plugin needs more, set
`WP_MEMORY_LIMIT=384M` in `.env` and run `docker compose up -d wordpress`. Check the
WordPress setting with `docker compose run --rm cli eval 'echo WP_MEMORY_LIMIT, PHP_EOL;'`.

The stack was tested on macOS, with Docker Desktop and with OrbStack. Linux is not tested. The containers write files as user 33, while your local folders belong to your user.

On Linux, if WordPress cannot write to `wp-content/`, run `sudo chown -R 33:33 wp-content`. This changes the ownership of that folder and its contents.

WordPress adds its default themes and two plugins to `wp-content/` on the first start. If `WP_CONTENT_DIR` points to an imported folder, WordPress also writes there.

The scripts read `.env` as shell code. Use a trusted local file. Put single quotes around values that contain spaces or literal dollar signs.

## Development only

The ports listen only on your computer. The default passwords are fixed, and the stack does not provide HTTPS.

Before 2026, this repository contained a hosting setup with nginx, Let's Encrypt and MySQL 5.7. That version remains in Git history.

## Licence

GPL-2.0-or-later, the same licence as WordPress. See [LICENSE](LICENSE).
