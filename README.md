# Cloudflare Product Infrastructure Templates
This repository contains infrastructure-as-code templates for Cloudflare products that require customer-side cloud infrastructure.
## Available Templates
| Product | Cloud Providers | Description |
|---------|-----------------|-------------|
| [Cloud Data Security (CDS)](./cds/) | AWS, GCP | Infrastructure for DSPM scanning of cloud storage |
## Prerequisites
- [Terraform](https://www.terraform.io/downloads) >= 1.9.3
- Appropriate cloud provider credentials (AWS or GCP)
- A Cloudflare account with the relevant product enabled
## Usage
Each product directory contains Terraform modules for supported cloud providers. Navigate to the relevant product and cloud provider directory for specific instructions:
```
<product>/
├── terraform/
│   ├── aws/          # Commercial AWS
│   └── gcp/          # Commercial GCP
└── terraform-fed/
    ├── aws/          # FedRAMP AWS (GovCloud)
    └── gcp/          # FedRAMP GCP
```
## Documentation
- [Cloudflare Developer Docs](https://developers.cloudflare.com/)
- [Cloudflare One Integrations](https://developers.cloudflare.com/cloudflare-one/integrations/)
## Support
- **Issues & Feature Requests**: [GitHub Issues](https://github.com/cloudflare/cf-product-infrastructure-templates/issues)
- **Community**: [Cloudflare Community Forums](https://community.cloudflare.com/)
- **Enterprise Support**: [Cloudflare Support](https://developers.cloudflare.com/support/contacting-cloudflare-support/)
