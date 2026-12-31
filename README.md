# CloudFormation Nested Stack Template : API Gateway HTTP API Custom Domain

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain?label=Release)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain/actions/workflows/ci.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-YAML-blue)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-api-gateway-http-api-custom-domain/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/5f00bdd9a41152a7aa4317db04d17fc2/raw/cfn-nested-aws-api-gateway-http-api-custom-domain.json)](https://gist.github.com/subhamay-bhattacharyya/5f00bdd9a41152a7aa4317db04d17fc2)

---

This repository contains a CloudFormation template that deploys an **API Gateway HTTP API** served from a **regional custom domain** (for example `ci-http-api.devl.aws-projects.site`), with a Route 53 alias record and a Lambda backend.

## Overview

The template is `cloudformation/template.yaml`. It is deployed as a single stack in two modes:

- **CI build** (`CiSuffix` is set): creates an ACM certificate, an HTTP API with a placeholder backend, and the custom domain that serves it.
- **Non-CI** (`CiSuffix` is empty): creates only the custom domain and its DNS record, attached to an existing HTTP API and an externally created certificate.

## What Gets Created

The stack always creates the custom domain resources:

| Logical ID | Type | Purpose |
| ----------- | ------ | --------- |
| `CustomDomain` | `AWS::ApiGatewayV2::DomainName` | Regional custom domain with TLS 1.2 |
| `CustomDomainApiMapping` | `AWS::ApiGatewayV2::ApiMapping` | Maps the custom domain to the `$default` stage of the API |
| `CustomDomainDnsRecord` | `AWS::Route53::RecordSet` | A alias record from `DomainName` to the regional domain |

When `CiSuffix` is set, the stack also creates `CiCertificate` (`AWS::CertificateManager::Certificate`), which issues the certificate for `DomainName` and validates it through `HostedZoneId`, along with the HTTP API resources. The custom domain then uses `CiCertificate`. Without `CiSuffix`, it uses the certificate in `CertificateArn` and maps to the API in `HttpApiId`.

The backend function is a placeholder. Replace `BackendFunction` with your real integration before using the API for anything beyond testing.

## Parameters

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `ProjectName` | String | `cfn-nested` | Prefix for API resource names. Lowercase letters, numbers, and hyphens; 1–20 characters. |
| `Environment` | String | `ci` | Deployment environment label. Allowed values: `ci`, `devl`, `test`, `prod`. |
| `CiSuffix` | String | `""` | CI build suffix. When set, the CI certificate and HTTP API resources are created, and the API name becomes `{ProjectName}-{Environment}-http-api-{CiSuffix}`. When empty, the custom domain attaches to `HttpApiId` and uses `CertificateArn`. |
| `SubDomainName` | String | `ci-http-api` | Subdomain label. The custom domain is `{SubDomainName}.{Environment}.{BaseDomainName}`, e.g. `ci-http-api.ci.aws-projects.site` with the default `Environment`. |
| `BaseDomainName` | String | `aws-projects.site` | Public domain whose hosted zone is `HostedZoneId`. |
| `CertificateArn` | String | placeholder ARN | Non-CI only: ARN of an externally created ACM certificate in the stack's region that covers `DomainName`. Ignored when `CiSuffix` is set. |
| `HttpApiId` | String | `""` | Non-CI only: ID of an existing HTTP API that the custom domain maps to. Ignored when `CiSuffix` is set. |
| `StageName` | String | `$default` | Non-CI only: stage of the existing HTTP API that the custom domain maps to. Ignored when `CiSuffix` is set. |
| `HostedZoneId` | String | `Z04971833SSSXE4CFQ3M` | Public Route 53 hosted zone that contains `DomainName`. |

## Outputs

`CustomDomainUrl` and `CustomDomainRegionalDomainName` are always returned. These outputs are only returned when `CiSuffix` is set:

- `HttpApiId` — ID of the HTTP API
- `HttpApiDefaultEndpoint` — Default `execute-api` endpoint of the API

## Prerequisites

- A public Route 53 hosted zone that contains `DomainName`. The custom domain's alias record is written to this zone, and in CI mode so are the certificate's DNS validation records.
- Non-CI only: an ACM certificate in the stack's region that covers `DomainName`, and an existing HTTP API whose ID is `HttpApiId`.

## Usage

### Deploy with the AWS CLI

Override the parameters on the command line; `aws cloudformation deploy` does not read `parameters.json` directly. The example below is a CI build, so `CertificateArn` and `HttpApiId` are not needed.

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-http-api-dev-ci \
  --region us-east-1 \
  --parameter-overrides \
    ProjectName=cfn-nested \
    Environment=devl \
    CiSuffix=pipeline-12345 \
    SubDomainName=ci-http-api \
    BaseDomainName=aws-projects.site \
    HostedZoneId=Z0000000000000
```

### Test the API

```bash
curl https://ci-http-api.devl.aws-projects.site/
```

Expected response: `{"status":"ok","route":"/"}`

### CI Pipeline

`.github/workflows/ci.yaml` reads the stack name, template file, and parameter file from `cloudformation/stack-config.json` and runs the shared CI build workflow. The pipeline sets `CiSuffix`, so each run creates the API resources.

## Naming

| Resource | Name |
| ----------- | ------ |
| HTTP API | `{ProjectName}-{Environment}-http-api-{CiSuffix}` |

## Best Practices Implemented

- ✅ TLS 1.2 minimum security policy on the custom domain
- ✅ Least-privilege Lambda execution role (basic logging only)
- ✅ API resources and the CI certificate are created only when a CI suffix is supplied
- ✅ Parameter validation for project name and domain name
- ✅ ACM certificate created and DNS-validated by the stack
- ✅ Stack tags on the HTTP API for ownership and environment

## License

MIT
