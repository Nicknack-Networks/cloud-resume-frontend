# Cloud Resume Challenge

My implementation of the [Cloud Resume Challenge](https://cloudresumechallenge.dev/),
built while studying for the AWS Solutions Architect Associate certification.

## Live Site
http://resumestatic.nicholasmedina.com

## Architecture (current)
- **S3** – hosts the static site (HTML/CSS) with static website hosting enabled
- **Route 53** – A record (Alias) mapping the custom domain to the S3 website endpoint

## Roadmap
- [ ] CloudFront distribution for CDN + HTTPS
- [ ] ACM TLS certificate
- [ ] Visitor counter (JavaScript → API Gateway → Lambda → DynamoDB)
- [ ] Infrastructure as Code (Terraform)
- [ ] CI/CD with GitHub Actions

## What I Learned
- Difference between the S3 REST endpoint and the website endpoint
- Why S3 website hosting is HTTP-only (and why CloudFront is needed for HTTPS)
- Why a Route 53 Alias record beats a CNAME at the zone apex
