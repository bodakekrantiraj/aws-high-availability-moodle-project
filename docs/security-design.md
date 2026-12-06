# Security design

## Principle
Each layer accepts traffic only from the layer in front of it (least privilege).

## Where each part lives
| Part | Subnet type | Public IP |
|---|---|---|
| Application Load Balancer | Public | Yes |
| NAT gateway | Public | Yes (outbound only) |
| Moodle servers (Auto Scaling) | Private (app) | No |
| RDS MySQL, ElastiCache Redis, EFS | Private (data) | No |

## Security groups
| Security group | Allows in | From |
|---|---|---|
| `alb_sg` | HTTP 80, HTTPS 443 | The internet |
| `app_sg` | HTTP 80 | `alb_sg` only |
| `efs_sg` | NFS 2049 | `app_sg` only |
| `redis_sg` | TCP 6379 | `app_sg` only |
| `db_sg` | MySQL 3306 | `app_sg` only |

## Traffic path
Internet -> Route 53 -> Internet Gateway -> ALB (HTTPS) -> Moodle servers -> EFS, Redis, RDS

## Other measures
- The database has Public access set to No
- Private servers reach the internet for updates only through the NAT gateway
- The temporary SSH and "My IP" rules were removed after setup
- HTTPS certificate from AWS Certificate Manager on the load balancer
- User sessions live in Redis, so servers stay stateless and can be replaced at any time
- No passwords, keys or `config.php` are stored in this repository (`.gitignore` blocks them)

## Possible improvements
- Move the database to Multi-AZ, or Aurora
- Add AWS WAF and CloudFront in front of the ALB
- Use AWS Secrets Manager for the database password
- Use Session Manager instead of SSH
- Redirect HTTP to HTTPS and add HSTS
