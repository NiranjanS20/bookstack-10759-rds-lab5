# BookStack on AWS EC2 with Amazon RDS (MariaDB)

Cloud Computing Lab 5 — Assignment 1: migrating the Lab 4 BookStack deployment from a
local MariaDB database to a managed Amazon RDS MariaDB instance.

## Stack

| Component | Detail |
|---|---|
| Application | BookStack (Laravel), served via Nginx + PHP-FPM |
| Compute | Amazon EC2 (Ubuntu) |
| Database (Lab 4) | Local MariaDB on the EC2 instance |
| Database (Lab 5) | Amazon RDS — MariaDB |

## RDS instance details

| Setting | Value |
|---|---|
| Engine | MariaDB |
| Engine version | 11.8.8 |
| DB instance identifier | `bookstack-rds` |
| Instance class | `db.t3.micro` (Free Tier) |
| Storage | 20 GB (gp2/gp3, default) |
| Multi-AZ | No |
| Public accessibility | No |
| VPC | Same VPC as the EC2 instance |
| DB parameter group | `bookstack-custom-params` (custom, MariaDB family) |
| Authentication | Password authentication, self-managed credentials |

## Security

- RDS **Public access: No** — the instance has no public endpoint.
- The RDS security group (`rds-bookstack-sg`) allows inbound **MySQL/Aurora (3306)** from
  a single source: the **EC2 instance's security group ID**. No CIDR-based rule
  (e.g. `0.0.0.0/0`) is present.
- This restricts database access to the application tier only, per the assignment's
  security requirement.

## Migration steps (Lab 4 local DB → RDS)

The existing Lab 4 dataset was migrated rather than starting from an empty schema, so
books, pages, permissions, and users carried over.

1. Create an empty schema on RDS with the correct charset/collation:
   ```sql
   CREATE DATABASE bookstack CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```
2. Dump the local database from the EC2 instance:
   ```bash
   mariadb-dump -u bookstack -p bookstack > bookstack_backup.sql
   ```
3. Import the dump into RDS:
   ```bash
   mysql -h <rds-endpoint> -P 3306 -u admin -p bookstack < bookstack_backup.sql
   ```
4. Validate the migration by comparing row counts between the local DB and RDS.
   BookStack stores books/chapters/pages in a unified `entities` table rather than
   separate tables, so the check used was:
   ```sql
   SELECT type, COUNT(*) FROM entities GROUP BY type;
   ```

## Application cutover (`.env` change)

BookStack's `.env` was updated to point at the RDS endpoint instead of the local
database:

```diff
- DB_HOST=127.0.0.1
+ DB_HOST=<rds-endpoint>.ap-south-1.rds.amazonaws.com
  DB_PORT=3306
  DB_DATABASE=bookstack
- DB_USERNAME=bookstack
- DB_PASSWORD=<redacted>
+ DB_USERNAME=admin
+ DB_PASSWORD=<redacted>
```

> **Note:** `.env` is git-ignored in this repo. Credentials above are illustrative only —
> actual values are never committed. See `.env.example` for the variable names without
> values.

After editing `.env`, the application config cache was cleared and the web stack was
restarted to pick up the change:

```bash
php artisan config:clear
sudo systemctl restart php8.5-fpm
sudo systemctl restart nginx
```

## Troubleshooting: SSL / `require_secure_transport`

**Symptom:** After switching `DB_HOST` to the RDS endpoint, the app returned an
HTTP 500. `storage/logs/laravel.log` and a direct connection test via
`php artisan tinker` surfaced the real error:

```
PDOException: SQLSTATE[HY000] [3159] Connections using insecure transport are
prohibited while --require_secure_transport=ON.
```

**Cause:** RDS MariaDB enforces TLS by default via the `require_secure_transport`
engine parameter. The application was configured to connect without SSL.

**Fix:**
1. Created a custom DB parameter group for the MariaDB family
   (`bookstack-custom-params`).
2. Set `require_secure_transport = 0` in that parameter group.
3. Attached the parameter group to the RDS instance (Modify → Apply immediately).
4. Rebooted the instance — the parameter-group *attachment* itself required a reboot
   to fully apply, shown by RDS's "Pending reboot" indicator even though the parameter
   itself is dynamic.
5. Re-tested the connection with:
   ```bash
   php artisan tinker --execute="DB::connection()->getPdo(); echo 'Connected OK';"
   ```

**Secondary issue found during the same pass:** `APP_URL` in `.env` still referenced
an old EC2 public IP from an earlier stop/start (EC2 public IPs change on stop/start
unless an Elastic IP is attached). This caused the app to issue redirects to a
now-unreachable address. Fixed by updating `APP_URL` to the current public IP and
clearing all Laravel caches (`config:clear`, `cache:clear`, `route:clear`,
`view:clear`).

## CRUD validation

All four operations were performed through the live application UI (not the database
console), confirming the app reads/writes through RDS end-to-end:

- **Create** — new shelf, book, and page
- **Read** — existing migrated page opened, content intact
- **Update** — new page's content edited and saved
- **Delete** — test page/book removed

Row counts on `entities` were compared before and after via:
```sql
SELECT type, COUNT(*) FROM entities GROUP BY type;
```

## Repo structure

```
.
├── README.md
├── .env.example          # variable names only, no secrets
├── config/               # redacted app config (if included)
├── deploy/               # systemd/nginx configs used for this deployment
└── screenshots/          # evidence referenced in the lab report
```

## Related

- Lab 4 post-lab report: BookStack deployment on EC2 (local MariaDB)
- Lab 5 Assignment 1 report: architecture, security, migration, and CRUD evidence (PDF)
