# AWS WAF CloudFormation Template

![CloudFormation](https://img.shields.io/badge/CloudFormation-FF4F00?style=flat&logo=amazonaws&logoColor=white)
![WAF](https://img.shields.io/badge/AWS_WAF-DD344C?style=flat&logo=amazonaws&logoColor=white)
![Security](https://img.shields.io/badge/OWASP_Top_10-000000?style=flat&logo=owasp&logoColor=white)

## What It Does

This CloudFormation template deploys an AWS Web Application Firewall (WAF) with multi-layer security controls to protect web applications from common threats.

## Security Layers

1. **IP Blacklist** - Blocks known malicious IPs
2. **IP Whitelist** - Allows trusted corporate/partner IPs
3. **Geographic Filtering** - Restricts access by country
4. **Rate Limiting** - Prevents DDoS and brute force attacks
5. **AWS Managed Rules** - OWASP Top 10 and SQL injection protection

## Quick Deploy

```bash
aws cloudformation create-stack \
  --stack-name my-waf \
  --template-body file://waf-template.yaml \
  --parameters \
    ParameterKey=WebAclName,ParameterValue=my-web-acl \
    ParameterKey=AllowedCountries,ParameterValue="US,CA" \
    ParameterKey=RateLimitPerIP,ParameterValue=2000 \
  --region us-east-1
```

## Parameters

- **WebAclName**: Name for your Web ACL (default: `demo-web-acl`)
- **AllowedCountries**: Country codes to allow (default: `US,CA`)
- **RateLimitPerIP**: Max requests per 5 minutes (default: `2000`)
- **ResourcePrefix**: Naming prefix (default: `demo`)

## Usage

After deployment, associate the WAF with your resources:

```bash
# For ALB
aws wafv2 associate-web-acl \
  --web-acl-arn <WebAclArn-from-outputs> \
  --resource-arn <your-alb-arn> \
  --region us-east-1
```

## Note

All IP addresses in this template are RFC 5737 documentation addresses (safe for demos). Replace with real IPs before production use.

Advanced rules (host header validation, URI allowlisting) were intentionally excluded to keep the demo simple.

## Architecture

```
Request → WAF Rules → Backend
          ├─ Blacklist (Block)
          ├─ Whitelist (Allow)
          ├─ Geoblocking (Block)
          ├─ Rate Limit (Block)
          └─ AWS Managed Rules (Block)
```

## Cost

Approximately $12-15/month + $0.60 per million requests.
