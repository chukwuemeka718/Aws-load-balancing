# AWS Load Balancing Lab

## Overview
This repository contains the files and documentation for the **AWS Load Balancing Lab**. The lab demonstrates how to deploy a website across multiple EC2 instances with high availability and automated scaling.

Key objectives achieved in this lab:

- Deploy a sample website on three EC2 instances.
- Configure an **Application Load Balancer (ALB)** to distribute traffic evenly.
- Set up **Auto Scaling** to dynamically add or remove instances based on CPU load.
- Monitor instance performance using **CloudWatch** metrics.

## Repository Contents
- `website/` : HTML, CSS, and JavaScript files for the website.
- `screenshots/` : Screenshots demonstrating:
  - Website accessible through the load balancer.
  - Different server IDs appearing as pages are refreshed.
  - Auto Scaling Group with multiple instances.
  - CPU spikes in CloudWatch due to stress testing.
- `testing_log.txt` : A log of which servers responded during load balancing tests and timeline of Auto Scaling events.
- `cost_estimate.pdf` : Plain text estimation of monthly costs for this setup.

## Usage Instructions
1. Open the load balancer URL in a browser to access the website.
2. Refresh multiple times to see traffic distributed across different servers (SERVER-1, SERVER-2, SERVER-3, AUTO-SCALED instances).
3. Review `testing_log.txt` for server response records and scaling events.
4. Check CloudWatch metrics to view CPU usage during load tests.

## Notes
- This setup uses **t2.micro instances** and a **custom AMI** created from the first deployed server.
- Auto Scaling is configured to maintain high availability with a desired minimum of 2 instances and a maximum of 6 instances.
- Cost estimates are included in `cost_estimate.pdf` for reference.

