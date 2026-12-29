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

This repository contains a CloudFormation template that deploys an **API Gateway HTTP API** served from a **regional custom domain** (for example `api.example.com`), with a Route 53 alias record and a Lambda backend.

## Overview

The template is `cloudformation/template.yaml`. It is deployed as a single stack and is designed to run in the CI build pipeline, where a non-empty `CiSuffix` creates the API resources. When `CiSuffix` is empty, the template creates no resources.

## What Gets Created

When `CiSuffix` is set, the stack creates:

| Logical ID | Type | Purpose |
| ----------- | ------ | --------- |
| `LambdaExecutionRole` | `AWS::IAM::Role` | Execution role for the backend function, with `AWSLambdaBasicExecutionRole` |
| `BackendFunction` | `AWS::Lambda::Function` | Node.js 20 placeholder backend that returns `{"status":"ok"}` |
| `HttpApi` | `AWS::ApiGatewayV2::Api` | HTTP API (`ProtocolType: HTTP`) |
| `HttpApiIntegration` | `AWS::ApiGatewayV2::Integration` | `AWS_PROXY` integration (payload format 2.0) to `BackendFunction` |
| `HttpApiDefaultRoute` | `AWS::ApiGatewayV2::Route` | `$default` route to the integration |
| `HttpApiStage` | `AWS::ApiGatewayV2::Stage` | `$default` stage with auto-deploy |
| `InvokeBackendPermission` | `AWS::Lambda::Permission` | Lets the HTTP API invoke `BackendFunction` |
| `CustomDomain` | `AWS::ApiGatewayV2::DomainName` | Regional custom domain with TLS 1.2 |
| `CustomDomainApiMapping` | `AWS::ApiGatewayV2::ApiMapping` | Maps the custom domain to the `$default` stage |
| `CustomDomainDnsRecord` | `AWS::Route53::RecordSet` | A alias record from `DomainName` to the regional domain |

The backend function is a placeholder. Replace `BackendFunction` with your real integration before using the API for anything beyond testing.

## Parameters

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `ProjectName` | String | `ztc-etl` | Prefix for API resource names. Lowercase letters, numbers, and hyphens; 1–20 characters. |
| `Environment` | String | `devl` | Deployment environment label. |
| `CiSuffix` | String | `""` | CI build suffix. When set, the API resources and custom domain are created and the API name becomes `{ProjectName}-{Environment}-http-api-{CiSuffix}`. When empty, no resources are created. |
| `DomainName` | String | — (required) | Fully qualified custom domain name, e.g. `api.example.com`. |
| `CertificateArn` | String | — (required) | ARN of an ACM certificate in the same region that covers `DomainName`. |
| `HostedZoneId` | AWS::Route53::HostedZone::Id | — (required) | Public Route 53 hosted zone that contains `DomainName`. |

## Outputs

These outputs are only returned when `CiSuffix` is set.

- `HttpApiId` — ID of the HTTP API
- `HttpApiDefaultEndpoint` — Default `execute-api` endpoint of the API
- `CustomDomainUrl` — Custom domain URL (`https://{DomainName}`)
- `CustomDomainRegionalDomainName` — Regional domain name of the custom domain (the DNS target)

## Prerequisites

- An ACM certificate in the deployment region that covers `DomainName`. For a regional custom domain, the certificate must be in the same region as the API.
- A public Route 53 hosted zone that contains `DomainName`.

## Usage

### Deploy with the AWS CLI

`CiSuffix` must be non-empty for any resource to be created. Override the parameters on the command line; `aws cloudformation deploy` does not read `parameters.json` directly.

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-http-api-dev-ci \
  --region us-east-1 \
  --parameter-overrides \
    ProjectName=cfn-nstd \
    Environment=devl \
    CiSuffix=pipeline-12345 \
    DomainName=api.example.com \
    CertificateArn=arn:aws:acm:us-east-1:123456789012:certificate/00000000-0000-0000-0000-000000000000 \
    HostedZoneId=Z0000000000000
```

### Test the API

```bash
curl https://api.example.com/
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
- ✅ Resources created only when a CI suffix is supplied
- ✅ Parameter validation for project name, domain name, and ACM certificate ARN
- ✅ Stack tags on the HTTP API for ownership and environment

## License

MIT
