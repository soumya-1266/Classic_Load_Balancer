# Classic Load Balancer (CLB) on AWS

# Project Overview

This project demonstrates how to deploy multiple EC2 web servers behind an AWS Classic Load Balancer (CLB) and distribute incoming traffic among them.

---

# AWS Services Used

- Amazon EC2
- Classic Load Balancer
- Security Groups
- Apache HTTP Server

---

# Step 1: Launch EC2 Instances

Launch two Amazon Linux EC2 instances.

Example:

- web-server-1
- web-server-2

Security Group Rules:

| Type | Port |
|--------|--------|
| SSH | 22 |
| HTTP | 80 |

---

# Step 2: Install Web Server

Connect to both instances.

```bash
sudo yum install httpd -y
sudo systemctl start httpd
sudo systemctl enable httpd
```

Create sample web pages.

# Server 1

```bash
echo "<h1>Hello from Web Server 1</h1>" | sudo tee /var/www/html/index.html
```

# Server 2

```bash
echo "<h1>Hello from Web Server 2</h1>" | sudo tee /var/www/html/index.html
```

---

# Step 3: Create Classic Load Balancer

Navigate to:

EC2 → Load Balancers → Create Load Balancer

Select:

Classic Load Balancer

Configure:

- HTTP
- Port 80

---

# Step 4: Add Instances to CLB

Register:

- web-server-1
- web-server-2

---

# Step 5: Configure Listeners

Listener Configuration:

| Load Balancer Port | Instance Port |
|-------------------|---------------|
| 80 | 80 |

Health Check:

```text
Protocol: HTTP
Port: 80
Path: /
```

Wait until both instances show:

Healthy

---

# Step 6: Test Load Balancing

Copy the CLB DNS Name.

Example:

```text
http://my-clb-123456.ap-south-1.elb.amazonaws.com
```

Refresh multiple times.

Expected Output:

```text
Hello from Web Server 1
```

and

```text
Hello from Web Server 2
```

---

# Step 7: Compare with ALB

# Classic Load Balancer (CLB)

- Basic load balancing
- Supports HTTP, HTTPS, TCP
- No path-based routing

# Application Load Balancer (ALB)

- Layer 7 Load Balancer
- Path-based routing
- Host-based routing
- Better support for microservices

---

# Project Outcome

Successfully deployed two EC2 web servers behind a Classic Load Balancer and verified traffic distribution and health checks.
