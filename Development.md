> **Important:** This documentation is still under construction, methods and/or properties may be missing  or not fully documented

<br>

This is a more technical documentation, in this document is assumed that you already changed your terminal to your plugin root directory.

## Requirements

- WP-CLI, to install, follow [this](https://wp-cli.org/#installing) instructions.
- Composer, to install, follow [this](https://getcomposer.org/doc/00-intro.md) instructions.

<br />

## Install dependencies

To install all dependencies you must run:
```bash
composer install
```

<br />

## PHPUnit tests

Run the installation script:

``` bash
bin/install-wp-tests.sh dbname dbuser dbpass dbhost latest
```

Where

* `dbname` – This is the name of the database that will be created.
* `dbuser` - Our MySQL username.
* `dbpass` - Our MySQL password.
* `dbhost` - The MySQL server host.
* `lastest` - The version of WordPress to install.

#### Run the Sample Unit Test

PHPUnit 7.x is installed as development dependency to avoid conflict with another version installed in your system. To run the tests associated with our plugin run the following command:

```bash
php vendor/phpunit/phpunit/phpunit
```

<br />

## Generate a .POT file

To generate a .POT file to add translations to this plugin run this:

```bash
wp i18n make-pot .
```

<br />

## Create a distribution archive

Previous to generate you need install `wp dist-archive` package command, to do this run:

```bash
wp package install wp-cli/dist-archive-command
```

To create a distribution zip archive in `wp-content/plugins/` based on the plugin's `.distignore` file run this:

```bash
composer install --no-dev --optimize-autoloader
wp dist-archive .
```

