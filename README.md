# Python_for_Beginners
This repo documents my 90-day journey of learning **Python for DevOps**.   Each week I explore a new concept and build small projects, leading up to real-world DevOps automation tools.

*********************************************************************************

Week 1: Python Basics
•	Variables, data types, operators
•	Strings (slicing, formatting)
•	Lists, Tuples, Dictionaries, Sets
•	Practice: write a script to manage a to-do list in Python

Week 2: Control Flow & Functions
•	If-else, loops
•	Functions (def, return values)
•	Error handling (try-except)
•	Practice: log parser script → count “ERROR” entries in a file
________________________________________
Week 3: File Handling & Regex
•	Reading/writing files (open)
•	Working with JSON & YAML (json, pyyaml)
•	Regex basics (re) for log search
•	Practice: parse a .log file, extract IP addresses
________________________________________
Week 4: System Automation
•	os module → environment variables, paths
•	subprocess → run shell commands
•	shutil → copy/move files
•	Practice: Python script to back up /var/log files to another directory
________________________________________
📅 Month 2: DevOps-Specific Python
Week 5: APIs & Requests
•	REST API basics
•	requests library → GET/POST, headers, auth
•	Practice: trigger Jenkins job via Python API
________________________________________
Week 6: Cloud Automation
•	AWS SDK (boto3) basics: EC2, S3, IAM
•	Practice: Python script → create an S3 bucket & upload a file
📌 Resource: Boto3 Documentation
________________________________________
Week 7: Docker & Kubernetes
•	Python Docker SDK: build/run containers
•	Kubernetes Python Client: list pods, restart deployments
•	Practice: script to check failed pods and restart them
________________________________________
Week 8: CI/CD Integration
•	Python in Jenkins pipelines (Groovy → call Python)
•	GitHub Actions with Python
•	Practice: Python script for automated tests before deploy

Week 9: Monitoring & Observability
•	Query Prometheus API via Python
•	Parse Grafana alerts (JSON)
•	Practice: Python script to check CPU usage & send Slack alert
________________________________________
Week 10: Infrastructure as Code Helpers
•	Parse & update YAML (Ansible, Kubernetes)
•	Automate Terraform variable files with Python
•	Practice: script to auto-update k8s-deployment.yaml image tag
________________________________________
Week 11: Security & DevSecOps
•	Scan Docker images with Trivy via Python subprocess
•	Manage secrets (AWS Secrets Manager, Vault SDK)
•	Practice: script to rotate API keys automatically
________________________________________
Week 12: Capstone Projects
Pick 1–2 projects for your GitHub portfolio:
1.	Log Monitoring Tool → Parse logs & send Slack alerts.
2.	AWS Auto-Scaler → Python + Boto3 to scale EC2s.
3.	K8s Health Checker → Restart failed pods automatically.
4.	CI/CD Helper → Python script to validate YAML before deploy.
