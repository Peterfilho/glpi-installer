# GLPI Installer

Bash script that automates the installation of [GLPI](https://glpi-project.org/) on Debian/Ubuntu (APT-based) servers, with Apache, PHP and MariaDB.

## What the script does

1. **Detects the operating system** from `/etc/os-release`, checks that it is an APT-based distro and identifies its family (Debian or Ubuntu, including derivatives via `ID_LIKE`) to pick the right PHP repository.
2. **Runs an initial environment check** and shows what is already on the server: PHP (presence and version), versions configured under `/etc/php`, Apache (presence, version and whether the service is active), database server (MariaDB or MySQL, version, service and whether root can connect) and whether the PHP repository is already configured.
3. **Collects the installation settings** interactively, with suggested defaults:
   - GLPI version (default: `11.0.8`)
   - PHP version (default: `8.2`, or the installed version when there is one)
   - GLPI database name and user
   - Database password (generates a random one with `openssl rand -hex 18`, or lets you enter one)
   - Installation path (default: `/var/www/glpi`)
   - Apache `ServerName` (optional)
4. **Builds an installation plan** with 14 steps, marking each one as `install` or `skip` depending on what is already in place on the server (see the section below). The plan can be accepted as is or adjusted step by step.
5. **Runs the selected steps**, each one isolated: if a step fails, the others continue. Steps that depend on a failed step are marked as skipped instead of being attempted.
6. **Saves the credentials** to `/root/glpi-install-credentials.txt` (permission `600`), also recording the result of the database step.
7. **Shows the final environment** (PHP, packages still missing, Apache, database and GLPI files) after the run.
8. **Prints a report** with the result of each step (`OK`, `FAIL` or `SKIP`, with the reason) and the total of successes, failures and skipped steps. The script exits with code `1` if any step failed.
9. **Shows the final instructions** only when everything required is ready, explaining that GLPI is not installed yet (that only happens through the web wizard) and what to do next. If something essential failed, the script shows which steps are blocking browser access.

The whole process is logged to `/var/log/glpi-install.log`.

> **Important:** the script does **not** remove the GLPI `install/` directory. It can only be
> removed after the installation wizard has been completed in the browser. Removing it earlier
> prevents GLPI from configuring language, license and database connection through the web interface.

## Steps and choosing what to install

The plan has these steps, in execution order:

| # | Step | Skipped by default when |
|---|---|---|
| 1 | Update APT package lists | never |
| 2 | Upgrade system packages (`apt-get upgrade`) | never |
| 3 | Install base packages (`curl`, `wget`, `unzip`, `gnupg`, etc.) | never |
| 4 | Configure the distro's PHP repository | the chosen PHP is already complete, or there is no known repository |
| 5 | Install PHP and the GLPI extensions | all packages for the chosen version are already installed |
| 6 | Install Apache | Apache is already installed |
| 7 | Install the MariaDB server | MariaDB or MySQL is already installed |
| 8 | Enable and start Apache and the database | never |
| 9 | Basic database hardening (equivalent to `mysql_secure_installation`) | the database server already existed before this run |
| 10 | Create the GLPI database and user | `config/config_db.php` already exists in the installation path |
| 11 | Download and extract GLPI | the same GLPI version is already in the installation path |
| 12 | Configure the Apache VirtualHost | never |
| 13 | Tune `php.ini` for GLPI | never |
| 14 | Apply GLPI file permissions | never |

After showing the plan, the script asks whether it should run as is. If you answer
`n`, you can mark each step `y` or `n` individually and review the plan again
before confirming.

Useful details:

- The PHP step installs **only the missing packages** for the chosen version, including
  `libapache2-mod-php`. The plan lists which packages will be installed.
- Packages are split into required and optional:
  - required: `php`, `php-cli`, `php-common`, `curl`, `gd`, `mbstring`, `mysql`, `xml`,
    `intl`, `zip`, `bcmath` and `libapache2-mod-php`;
  - optional: `imap`, `ldap`, `soap`, `snmp`, `apcu` and `bz2`.

  Optional packages are installed one by one. If the distro does not provide one of them (the
  most common case is `php-imap`, removed from recent releases), it is only reported as a warning
  in the final report, without failing the PHP step or the rest of the installation.
- If the chosen PHP version does not exist in the configured repositories, only the PHP step
  fails (with a message explaining what to do); the rest of the plan continues.
- If a database server is already installed and root cannot connect through the local socket,
  the script asks for the root password (up to three attempts) so it can create the GLPI database.
- An existing installation in `/var/www/glpi` is never deleted: if the download step runs,
  the current directory is moved to `<path>.backup.YYYYMMDDHHMMSS`.
- The plan warns when the database user already exists, because in that case the database step
  resets its password to the one entered in this run.

## Report and re-running

At the end, the script prints one line per step:

```
[  OK  ] Update APT package lists
[ FAIL ] Install PHP 8.2 and extensions                 exit code 1
[ SKIP ] Install Apache                                 Apache is already installed (Apache/2.4.58 (Ubuntu))
[ SKIP ] Tune PHP settings for GLPI                     dependency failed: Install PHP 8.2 and extensions

Succeeded: 8  Failed: 1  Skipped: 4
```

Because the initial check detects what is already in place, the script can be run as many
times as needed: fix the cause of the failure, run it again, and the steps already completed
show up in the plan as `skip`.

## PHP repository by distribution

The requested PHP version (default `8.2`) is often not in the distro's official repositories.
The script works out which repository to use on its own:

| Detected system | Repository used |
|---|---|
| Ubuntu and derivatives (`ID_LIKE=ubuntu`) | PPA `ondrej/php` |
| Debian and derivatives (`ID_LIKE=debian`) | Sury (`packages.sury.org/php`) |
| Other APT-based distros | Only the distro's own repositories |

Notes:

- If the repository is already configured, the script simply reuses it, without asking or
  adding it again. Commented-out lines and disabled files (for example
  `.list.disabled`) do not count as configured.
- On Debian, the Sury repository is added with the key at
  `/usr/share/keyrings/sury-php.gpg` and `signed-by` in
  `/etc/apt/sources.list.d/sury-php.list`, using the detected system codename.
- If you decline adding the repository and the PHP version does not exist in the distro's
  repositories, only the PHP step fails and is reported in the final report; the other steps
  of the plan still run.

## Requirements

- APT-based Linux distribution (Debian/Ubuntu)
- Root access
- Internet connection (to download packages and GLPI from GitHub Releases)

## Usage

Run directly, without cloning the repository:

```bash
sudo bash -c "$(curl -fsSL https://raw.githubusercontent.com/Peterfilho/glpi-installer/refs/heads/master/glpi-installer.sh)"
```

Or download the script first, which lets you review it before running:

```bash
curl -fsSLO https://raw.githubusercontent.com/Peterfilho/glpi-installer/refs/heads/master/glpi-installer.sh
sudo bash glpi-installer.sh
```

The script is interactive: press Enter to accept each suggested default or type a custom
value. Before changing anything on the system, it shows what is already installed and the
step plan, which can be accepted in full or adjusted step by step.

> **Warning:** do not use `curl ... | sudo bash`. In that form `stdin` is taken by the
> download and the script's prompts cannot read your answers.

## After the installation

The script leaves the server (Apache, PHP, MariaDB and the GLPI files) ready, but the GLPI
installation itself is only completed through the web wizard. Follow these steps:

1. **Open the URL** shown at the end of the run (or `http://SERVER_IP` if you did not
   configure a `ServerName`).
2. **Complete the GLPI web wizard**: language, license acceptance, requirements check and,
   in the database step, use the details shown at the end of the run
   (or saved in `/root/glpi-install-credentials.txt`).
3. At the end of the wizard, GLPI creates the default users `glpi/glpi`, `tech/tech`,
   `normal/normal` and `post-only/postonly`. Log in and change their passwords (or disable
   the ones you will not use).
4. **Only after completing the wizard**, remove the `install/` directory
   (GLPI does not work normally while it exists):
   ```bash
   rm -rf /var/www/glpi/install
   ```
5. Set a strong password for the MariaDB root user, if not done yet:
   ```bash
   sudo mariadb
   ALTER USER 'root'@'localhost' IDENTIFIED BY 'STRONG_PASSWORD';
   FLUSH PRIVILEGES;
   ```

## Generated files

| File | Description |
|---|---|
| `/var/log/glpi-install.log` | Full log of the script run |
| `/root/glpi-install-credentials.txt` | Database credentials and installation details (permission `600`) |
| `/etc/apache2/sites-available/glpi.conf` | Apache VirtualHost created for GLPI |

## Disclaimer

This script makes changes to the system (package installation, database creation, Apache and PHP configuration). Review it before running it in production environments.

## Contributing

PRs are welcome! Feel free to open an issue or send a pull request with improvements, fixes or support for new distributions.

## License

This project is licensed under the [MIT License](LICENSE).
