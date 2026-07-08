# MacOS-Frappe-ERPNext-Installation-Guide
## 1. Prerequisites

- macOS (Intel or Apple Silicon)
- Admin access to install Homebrew packages

## 2. Install Homebrew

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## 3. Install required packages

Use **Python 3.11** — not 3.12. Frappe v15 officially supports Python 3.10–3.11; 3.12 is known to break the build (RestrictedPython / flit_core syntax errors). Keep the same Python version through every later step.

```bash
brew install python@3.11 git redis mariadb node@18
brew install --cask wkhtmltopdf
```

> If the `wkhtmltopdf` cask fails to install, Homebrew has periodically pulled this cask over licensing issues. Check with `brew search wkhtmltopdf` first; if it's unavailable, download the macOS package directly from [wkhtmltopdf.org](https://wkhtmltopdf.org/downloads.html).

## 4. Configure MariaDB

Open the config file:

- Apple Silicon: `nano /opt/homebrew/etc/my.cnf`
- Intel: `nano /usr/local/etc/my.cnf`

Append:

```ini
[mysqld]
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci
bind-address = 127.0.0.1

[mysql]
default-character-set = utf8mb4
```

Restart MariaDB:

```bash
brew services restart mariadb
```

## 5. Set the MariaDB root password

On a fresh Homebrew MariaDB install, `sudo mysql -u root -p` is a Linux habit and often fails on macOS (no socket-auth root, blank password). Try without `sudo` first:

```bash
mysql -u root
```

Then inside the MySQL prompt:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';
FLUSH PRIVILEGES;
EXIT;
```

If `mysql -u root` refuses a connection, use `sudo mysql -u root` as a fallback — but confirm which one worked for your machine, since this is the single most common blocker in this guide.

## 6. Set up the project folder and virtual environment

```bash
mkdir erpnext
cd erpnext
python3.11 -m venv env
source env/bin/activate
```

## 7. Install Frappe Bench

```bash
pip3 install frappe-bench
```

## 8. Initialize the bench

Pick **one** project name and use it consistently in every command that follows — this is where most scripts break (initializing as one name, then `cd`-ing into another).

```bash
bench init --python python3.11 frappe_bench_name --frappe-branch version-15
cd frappe_bench_name
```

## 9. Create and select a site

```bash
bench new-site demo.local
bench use demo.local
```

## 10. Get and install ERPNext

```bash
bench get-app erpnext --branch version-15
bench install-app erpnext
```

## 11. Start the bench

```bash
bench start
```
---

## Common macOS-specific gotchas

| Symptom | Cause | Fix |
|---|---|---|
| `bench init` fails with syntax errors in `flit_core` / `RestrictedPython` | Python 3.12 in use | Rebuild venv with `python3.11` |
| `cd: no such directory` right after `bench init` | Bench folder name ≠ the name you `cd` into | Use the exact name passed to `bench init` |
| `bench use` complains site doesn't exist | Site name in `bench use` doesn't match `bench new-site` | Keep the site name identical across both commands |
| `Access denied for user 'root'@'localhost'` | Wrong root-login method for Homebrew MariaDB | Try `mysql -u root` without `sudo` and without `-p` first |
| Commands fail with "command not found" or odd flag errors when pasted | Smart quotes / en-dashes from Word or web pages | Retype `--flag` and `'value'` manually, or paste into a plain-text editor first to strip formatting |
| `wkhtmltopdf` cask install fails | Cask periodically removed from homebrew-cask | Install the `.pkg` manually from wkhtmltopdf.org |
