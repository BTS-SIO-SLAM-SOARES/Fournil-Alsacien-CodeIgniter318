# Le Fournil Alsacien

A bakery website built with PHP and CodeIgniter 3.1.8. The coursework covers customer registration, sign-in and orders.

[Watch the demo](docs/demo.mp4) · [Explore the controller](codeIgniter318/application/controllers/Welcome.php)

## Local setup

Use an isolated local PHP environment compatible with this archived CodeIgniter release.

1. Import `BDD/BDD_Le fournil alsacien.sql` into a local MySQL database.
2. Configure `codeIgniter318/application/config/database.php` for that database. Check the base URL in `application/config/config.php` inside the same CodeIgniter directory.
3. Run `php -S 127.0.0.1:8080 -t codeIgniter318` from the repository root.
4. Visit `http://127.0.0.1:8080/index.php`. Try the registration and sign-in forms with a test account.

The active controller is `Welcome.php`. The file `Welcome_ancVersion.php` preserves an earlier version.
