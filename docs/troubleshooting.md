# Troubleshooting log

Problems I hit while building Moodle on AWS, with the cause and the fix.

| # | Problem | Cause | Fix |
|---|---|---|---|
| 1 | Moodle install blocked, PHP 8.5 found | Ubuntu 26.04 ships PHP 8.5, and Moodle 4.5 supports PHP 8.1 to 8.3 | Relaunched the server on Ubuntu 24.04 (PHP 8.3) |
| 2 | `moodle` database missing in RDS | Initial database name was not set when creating RDS | Connected with the MySQL client and ran `CREATE DATABASE moodle` |
| 3 | Redis cache subnet group listed a public subnet | Default subnet selection included all subnets | Edited the subnet group to keep only the 2 private data subnets |
| 4 | SSH to the Auto Scaling servers timed out | They are in private subnets with no public IP (by design) | Used a temporary server in a public subnet when I needed shell access |
| 5 | Browser showed a certificate name error | The ACM certificate was issued for a different name than the address I opened | Pointed the Route 53 record at the name that matches the certificate |
| 6 | `DNS_PROBE_FINISHED_NXDOMAIN` on my PC, but the site opened on mobile | Local DNS cache held an old failed lookup | Flushed DNS, tested with `nslookup <domain> 8.8.8.8`, and confirmed on mobile data |
| 7 | Route 53 hosted zone had the wrong name | I typed a placeholder instead of my real domain | Deleted the zone, created it again, and updated the NS records at the domain registrar |
| 8 | Moodle pages used `http://` links behind HTTPS and looked unstyled | `config.php` had a fixed `http` address, and the ALB ends HTTPS before the servers | Made `wwwroot` follow the `X-Forwarded-Proto` header, and applied it through launch template user data plus an instance refresh |
| 9 | New servers failed ALB health checks with HTTP 500 | My first script set `sslproxy = true` even for plain HTTP health checks | Set `sslproxy` only when the request is HTTPS, created a new template version, ran another instance refresh |
| 10 | VPC would not delete | A network interface still belonged to ElastiCache | Deleted the Redis cache and its subnet group first, then the VPC |

## What I learned
- Check version compatibility (OS, PHP, app) before installing
- Private servers need a different way in: a bastion, Session Manager or a temporary server
- Changing a launch template does nothing for running servers until an instance refresh replaces them
- Delete resources in dependency order to avoid blocked deletes
