# CyberWithAfshan — 3-Tier Highly Available AWS Architecture

A fully deployable, single-file CloudFormation stack that builds a production-pattern 3-tier
web application: a branded training-inquiry form (Web → App → Database), highly available
across two Availability Zones, with strict security-group-to-security-group isolation between
every layer.

> Deploy it, break it on purpose, watch it heal, and inspect the data — this project is built
> to be demoed live, not just read.

---

## Table of Contents

- [What This Project Is](#what-this-project-is)
- [Why This Project Matters for a Solutions Architect](#why-this-project-matters-for-a-solutions-architect)
- [Architecture](#architecture)
- [AWS Services Used](#aws-services-used)
- [Realistic Scenario](#realistic-scenario)
- [Repository Contents](#repository-contents)
- [Deployment](#deployment)
- [Using the Application (GUI Walkthrough)](#using-the-application-gui-walkthrough)
- [Verifying Data in RDS](#verifying-data-in-rds)
- [High Availability Demo (Break It, Watch It Heal)](#high-availability-demo-break-it-watch-it-heal)
- [Security Design Decisions](#security-design-decisions)
- [Estimated Monthly Cost](#estimated-monthly-cost)
- [Cleanup](#cleanup)

---

## What This Project Is

A single CloudFormation template (`3tier-ha-stack.yaml`) that deploys, end to end, with one
command:

- **Presentation tier** — Nginx reverse proxies on an Auto Scaling Group, behind a public
  Application Load Balancer. This is the only thing the internet ever touches.
- **Application tier** — a Flask app on its own Auto Scaling Group, reachable only through a
  private internal Application Load Balancer. Renders a branded landing page, accepts training
  inquiries, and writes them to the database.
- **Data tier** — RDS MySQL, Multi-AZ, sitting in subnets with no route to the internet at all,
  reachable only from the app tier's security group.

Traffic flows one direction only:

```
Internet user → Public ALB → Nginx (Web ASG) → Internal ALB → Flask (App ASG) → RDS MySQL (Multi-AZ)
```

Nothing skips a hop. Nothing reaches backward.

---

## Why This Project Matters for a Solutions Architect

Anyone can get a Flask app talking to a database on a single EC2 instance in an afternoon.
That's not architecture — that's a script. The moment you have to answer *"what happens when
this instance dies," "what happens when this AZ dies,"* and *"what happens when someone puts an
EC2 instance in the wrong subnet,"* you're doing the actual job of a Solutions Architect:
designing for failure, not just for function.

**Security-group chaining teaches identity-based trust instead of location-based trust.**
The most common junior mistake is securing things by CIDR block (`allow 10.0.0.0/16`). This
project only ever allows traffic from *another security group ID*. An engineer can misconfigure
a subnet and the database still isn't reachable — because trust follows the security group, not
the network address. This is the same mental model behind zero-trust architecture, IAM least
privilege, and every AWS Well-Architected security review.

**It's a live demonstration of the Well-Architected Framework's five pillars, not a slide about
them:**

| Pillar | How this project demonstrates it |
|---|---|
| Reliability | Multi-AZ everything, ASG self-healing, RDS automatic failover |
| Security | No SSH keys, no open ports beyond 80/443, Secrets Manager instead of hardcoded credentials, IMDSv2 enforced, admin data gated behind a token |
| Performance efficiency | The two compute tiers scale independently based on their own load |
| Cost optimization | Every expensive resource (NAT Gateways, ALBs, Multi-AZ RDS) is a deliberate, explainable trade-off |
| Operational excellence | The entire environment is defined in one template — it can be destroyed and rebuilt identically |

**It teaches tier isolation as a business continuity tool, not a diagram convention.** Because
the app tier and DB tier are decoupled by an internal ALB, the application logic can be patched,
redeployed, or replaced entirely without the web tier or database ever noticing.

**It's realistic scope, not a toy.** Almost every AWS Solutions Architect Associate (SAA-C03)
exam domain shows up here as a decision with a reason, not a checkbox feature: VPC design, high
availability, security groups vs. NACLs, IAM roles vs. users, RDS Multi-AZ vs. Read Replicas, ALB
vs. NLB, Secrets Manager vs. Parameter Store.

**It's honest about trade-offs.** Two NAT Gateways instead of one costs more but survives an AZ
failure correctly. An internal ALB adds cost and a hop but decouples the tiers. Gating admin data
behind a token instead of showing it publicly costs a little extra code but avoids a real data
leak. Learning to *justify* a decision, including its cost, is what separates "I followed a
tutorial" from "I can defend this design in a client meeting."

---

## Architecture

```
                              ┌─────────────────────┐
                              │   Internet users     │
                              └──────────┬───────────┘
                                         │  :80 / :443
                              ┌──────────▼───────────┐
                              │      Public ALB       │   (public subnets, 2 AZs)
                              └──────────┬───────────┘
                                         │  :80  (source = ALB SG)
                    ┌────────────────────┴────────────────────┐
                    │           Web tier subnets (private)      │
                    │  ┌─────────────────┐  ┌─────────────────┐ │
                    │  │  Nginx (AZ-a)   │  │  Nginx (AZ-b)   │ │   Auto Scaling Group
                    │  └─────────────────┘  └─────────────────┘ │   min 2 / max 4
                    └────────────────────┬────────────────────┘
                                         │  :80  (source = Web SG)
                              ┌──────────▼───────────┐
                              │     Internal ALB       │   (private)
                              └──────────┬───────────┘
                                         │  :5000  (source = Internal ALB SG)
                    ┌────────────────────┴────────────────────┐
                    │           App tier subnets (private)      │
                    │  ┌─────────────────┐  ┌─────────────────┐ │
                    │  │  Flask (AZ-a)   │  │  Flask (AZ-b)   │ │   Auto Scaling Group
                    │  └─────────────────┘  └─────────────────┘ │   min 2 / max 4
                    └────────────────────┬────────────────────┘
                                         │  :3306  (source = App SG)
                    ┌────────────────────┴────────────────────┐
                    │         DB tier subnets (isolated)        │
                    │  ┌─────────────────┐  ┌─────────────────┐ │
                    │  │ RDS primary     │◄─┤ RDS standby     │ │   Multi-AZ, auto failover
                    │  │   (AZ-a)        │  │   (AZ-b)        │ │
                    │  └─────────────────┘  └─────────────────┘ │
                    └────────────────────────────────────────┘
```

Every arrow above corresponds to exactly one security group rule, and every rule's source is
another security group ID — never a CIDR block. Each private tier reaches the internet
(for patching, `pip install`, and calling AWS APIs) only through per-AZ NAT Gateways, so a NAT
failure in one AZ never breaks the other AZ's outbound path.

---

## AWS Services Used

| Category | Service | What it's doing |
|---|---|---|
| Networking | VPC (`10.0.0.0/16`) | Isolated network containing every resource |
| Networking | Internet Gateway | Connects public subnets (ALB, NAT) to the internet |
| Networking | NAT Gateway ×2 | One per AZ; private instances get outbound-only internet |
| Load Balancing | Public ALB | Internet-facing entry point, routes to the web tier |
| Load Balancing | Internal ALB | Private load balancer, routes web tier traffic to the app tier |
| Security | Security Groups | SG-to-SG chaining so no tier can skip a hop |
| Compute | Web Auto Scaling Group | 2–4 EC2 instances across 2 AZs running Nginx (reverse proxy) |
| Compute | App Auto Scaling Group | 2–4 EC2 instances across 2 AZs running Flask (business logic) |
| Access | IAM Role + Systems Manager | No SSH keys or open port 22; Session Manager access only |
| Data | RDS MySQL (Multi-AZ) | Primary + synchronous standby, automatic failover on outage |
| Secrets | Secrets Manager | Auto-generates and stores the DB master password and the admin-panel token — nothing is hardcoded |
| Deployment | CloudFormation | One YAML template deploys and manages the entire stack |

---

## Realistic Scenario

**Client:** NorthPeak Retail (fictional mid-size e-commerce company)

NorthPeak's storefront ran on two manually managed EC2 instances behind no load balancer, with
MySQL running on the same box as the web server. A regional AZ outage took the storefront down
for four hours during a promotional sale. This project is the redesign that followed, built to:

1. Survive the loss of an entire Availability Zone with zero manual intervention.
2. Cleanly separate presentation, business logic, and data so each tier scales, patches, and
   secures independently.
3. Never expose the database — or even the application servers — directly to the internet.
4. Be torn down and rebuilt identically in minutes, which rules out manual console changes
   ("ClickOps").

---

## Repository Contents

| File | Purpose |
|---|---|
| `3tier-ha-stack.yaml` | The complete, `cfn-lint`-validated CloudFormation template |
| `README.md` | This file |

---

## Deployment

**Prerequisites:** an AWS account and IAM permissions to create VPC, EC2, ELBv2, Auto Scaling,
RDS, Secrets Manager, and IAM resources.

```bash
aws cloudformation deploy \
  --template-file 3tier-ha-stack.yaml \
  --stack-name cyberwithafshan-3tier \
  --capabilities CAPABILITY_NAMED_IAM
```

Deployment takes roughly 12–18 minutes (RDS Multi-AZ provisioning is the long pole).

Get the application URL once it's done:

```bash
aws cloudformation describe-stacks \
  --stack-name cyberwithafshan-3tier \
  --query "Stacks[0].Outputs"
```

---

## Using the Application (GUI Walkthrough)

1. **Open the `ApplicationURL`** from the stack outputs in a browser. You'll land on the
   CyberWithAfshan-branded page — dark theme, neon accent, monospace font — with a training
   inquiry form.
2. **Fill out the form**: Name, Email, a dropdown for which training you're interested in
   (AWS Cloud Security, Penetration Testing, Cloud Architecture, Data Analytics, Other), and a
   free-text question box.
3. **Click `SEND_INQUIRY`.** You're redirected back to the same page with a green confirmation
   message. The submitted email is **not** echoed back on this public page — that's intentional
   (see [Security Design Decisions](#security-design-decisions)).
4. **Submit a few more entries** from different browsers/devices to build up sample data — this
   is useful before demoing the HA failover section, so you have visible proof that data
   persisted across an instance replacement.
5. **View submissions via the gated admin panel.** The public page never lists inquiries; you
   need the admin token:
   ```bash
   aws secretsmanager get-secret-value \
     --secret-id <AdminSecretArn from stack outputs> \
     --query SecretString --output text
   ```
   Then hit the admin endpoint with that token as a header (e.g. using `curl` or a browser
   extension that sets custom headers):
   ```bash
   curl -H "X-Admin-Token: <token from above>" http://<ApplicationURL>/admin
   ```
   This renders a second branded page listing every stored inquiry — name, email, training
   interest, message, and timestamp.

---

## Verifying Data in RDS

RDS has no OS to log into directly — you can only reach it *from inside the VPC*, and only from
a resource the database's security group explicitly trusts (the App tier). Never try to
"SSH into the DB instance" — that's not how a managed database works.

### Option A — Session Manager into an App tier instance, query directly

```bash
# Find an App tier instance
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=cyberwithafshan-3tier-app-instance" "Name=instance-state-name,Values=running" \
  --query "Reservations[].Instances[].InstanceId" --output text

# Connect
aws ssm start-session --target <instance-id>
```

Once connected, confirm you're on an App tier instance:

```bash
sudo systemctl status flaskapp
```

Then query using the app's own connection logic (it already knows how to fetch DB credentials
from Secrets Manager):

```bash
sudo python3 -c "
import sys; sys.path.insert(0, '/opt/app')
from app import get_connection
conn = get_connection()
cur = conn.cursor()
cur.execute('SELECT id, name, email, training_interest, message, created_at FROM training_inquiries ORDER BY id DESC')
for row in cur.fetchall():
    print(row)
conn.close()
"
```

### Option B — a real `mysql>` prompt (best for demos on camera)

```bash
sudo dnf install -y mariadb105

# Read connection details from the running process's own environment
# (not the unit file text — that has 'Environment=KEY=VALUE' which breaks naive parsing)
PID=$(systemctl show -p MainPID flaskapp --value)
DB_HOST=$(sudo cat /proc/$PID/environ | tr '\0' '\n' | grep '^DB_HOST=' | cut -d= -f2-)
SECRET_ARN=$(sudo cat /proc/$PID/environ | tr '\0' '\n' | grep '^SECRET_ARN=' | cut -d= -f2-)
DB_NAME=$(sudo cat /proc/$PID/environ | tr '\0' '\n' | grep '^DB_NAME=' | cut -d= -f2-)

DB_CREDS=$(aws secretsmanager get-secret-value --secret-id "$SECRET_ARN" --query SecretString --output text --region us-east-1)
DB_USER=$(echo $DB_CREDS | python3 -c "import sys,json; print(json.load(sys.stdin)['username'])")
DB_PASS=$(echo $DB_CREDS | python3 -c "import sys,json; print(json.load(sys.stdin)['password'])")

mysql -h "$DB_HOST" -u "$DB_USER" -p"$DB_PASS" "$DB_NAME"
```

At the `mysql>` prompt:

```sql
SELECT * FROM training_inquiries ORDER BY id DESC;
```

> **Why read from `/proc/$PID/environ` instead of grepping the unit file?** The unit file line
> looks like `Environment=DB_HOST=<value>` — two `=` signs. A naive `grep | cut -d= -f2` grabs
> the literal word `DB_HOST`, not the value. Reading the live process's actual environment avoids
> that parsing trap entirely.

---

## High Availability Demo (Break It, Watch It Heal)

1. Open the `ApplicationURL` in a browser tab and keep refreshing (or `watch -n1 curl -s <url>`
   in a terminal).
2. In the EC2 console, manually **terminate a running web-tier instance**. Keep refreshing — the
   surviving AZ absorbs traffic with near-zero downtime, and the ASG launches a replacement
   within a minute or two.
3. Force a database failover:
   ```bash
   aws rds reboot-db-instance --db-instance-identifier cyberwithafshan-3tier-mysql --force-failover
   ```
   Keep refreshing the app URL — there's a brief blip (30–60s) while RDS fails over to the
   standby, then the app recovers on the same endpoint with no configuration change.
4. Submit a new inquiry after the failover and pull the data again (see
   [Verifying Data in RDS](#verifying-data-in-rds)) — this proves data survived the failover
   because it lives in RDS, not on any individual instance.

---

## Security Design Decisions

- **Security groups reference security group IDs, never CIDR blocks** — trust follows identity,
  not network location.
- **No SSH key pairs, no open port 22** — access is exclusively via AWS Systems Manager Session
  Manager, using an IAM instance role.
- **IMDSv2 enforced** on both launch templates, closing the SSRF-to-credential-theft path.
- **RDS master password is never a template parameter or hardcoded** —
  `ManageMasterUserPassword: true` lets AWS generate and store it in Secrets Manager
  automatically.
- **Submitted student data (name/email/message) is never displayed on the public page** — it's
  only viewable through `/admin`, gated by a token stored in its own Secrets Manager secret.
- **RDS has `PubliclyAccessible: false`** and lives in subnets with no route to the internet at
  all — there's no network path from the internet even if a security group were misconfigured.
- **`DeletionPolicy: Snapshot`** on the database — a stack deletion still leaves a final snapshot
  behind, so a cost-saving teardown never silently loses data.

---

## Estimated Monthly Cost

Approximate, on-demand, `us-east-1`:

| Resource | Approx. cost |
|---|---|
| 2× NAT Gateway (hourly + data processing) | ~$65 |
| Public + Internal ALB (2×) | ~$33 |
| EC2 (4× t3.micro on-demand, web + app) | ~$60 |
| RDS db.t3.micro Multi-AZ | ~$50 |
| Data transfer, EBS, Secrets Manager | ~$10–15 |
| **Total** | **~$220–230/month** |

Costs vary by Region, usage, and Reserved/Savings Plan coverage — confirm with the AWS Pricing
Calculator before quoting a number to a client.

---

## Cleanup

```bash
aws cloudformation delete-stack --stack-name cyberwithafshan-3tier
aws cloudformation wait stack-delete-complete --stack-name cyberwithafshan-3tier
```

Remember: the RDS instance's `DeletionPolicy: Snapshot` means a final snapshot survives the
delete — check the RDS console afterward and remove it manually if you don't need it, or it will
continue to incur storage cost.
