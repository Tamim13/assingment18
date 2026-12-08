# Autoscaling Web App with Observability (AWS + Terraform)

## Architecture Overview
- **Region:** `ap-southeast-2`
- **Compute & Autoscaling:** EC2 Launch Template (`t3.micro` running Nginx with `/` and `/health` endpoints) managed by an Auto Scaling Group (`min_size = 2`, `desired_capacity = 2`, `max_size = 4`) with an `ASGAverageCPUUtilization` target-tracking scaling policy (`target_value = 50.0`) and `ELB` health checks.
- **Load Balancing:** Application Load Balancer (`app-alb`) listening on port `80` and forwarding traffic to target group `app-tg` with `/health` HTTP `200` checks.
- **Audit & Observability:** Multi-region AWS CloudTrail trail (`app-trail`) logging events to S3 bucket `app-cloudtrail-logs-970785194148`.

## Verification Evidence

### 1. ALB Routing & Health Checks
- ALB DNS: `http://app-alb-333973820.ap-southeast-2.elb.amazonaws.com`
- Paste `describe-target-health`, `curl -i .../health`, and `curl` round-robin output or browser screenshot here.

### 2. Automatic Instance Replacement
- Paste `DescribeScalingActivities` output showing instance termination and replacement launch here.

### 3. Autoscaling & Launch Template Update
- Paste ASG capacity / scaling output and `terraform apply -var="app_banner=Hello from EC2 - v2"` output here.

### 4. CloudTrail Audit Logs
- Paste `aws cloudtrail lookup-events` output (or CloudTrail console screenshot) here.
