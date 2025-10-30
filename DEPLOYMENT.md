# Azure Deployment Documentation

## Enterprise-Grade Deployment Pipeline Implementation

This document outlines Azure Static Web Apps deployment strategies, designed to demonstrate enterprise cloud deployment practices and Infrastructure as Code principles through personal project implementation.

## Architecture Overview

### Azure Resources Configuration
- **Static Web App**: `portfolio-loyd-johnson`
- **Resource Group**: `portfolio-site-rg`
- **Location**: `East US 2`
- **Custom Domain**: `www.loydjohnson.com`
- **SSL Certificate**: Automatically managed by Azure

### Deployment Strategy
- **Blue-Green Deployment**: Zero-downtime releases
- **Staging Slots**: Preview deployments before production
- **Automated Rollback**: Immediate reversion on deployment failures
- **CDN Integration**: Global content delivery network

## PowerShell Infrastructure as Code

### Initial Setup Commands
```powershell
# Connect to Azure
Connect-AzAccount
Set-AzContext -SubscriptionId "your-subscription-id"

# Create Resource Group
New-AzResourceGroup -Name "portfolio-site-rg" -Location "East US 2"

# Create Static Web App
$staticWebApp = New-AzStaticWebApp `
    -ResourceGroupName "portfolio-site-rg" `
    -Name "portfolio-loyd-johnson" `
    -Location "East US 2" `
    -RepositoryUrl "https://github.com/ljohnson2382/portfolio-site" `
    -Branch "main" `
    -AppLocation "." `
    -OutputLocation "dist" `
    -BuildCommand "npm run build"

# Get deployment token for GitHub Actions
$deploymentToken = Get-AzStaticWebAppSecret -ResourceGroupName "portfolio-site-rg" -Name "portfolio-loyd-johnson"
Write-Host "Deployment Token: $($deploymentToken.Property.apiKey)"
```

### Custom Domain Configuration
```powershell
# Add custom domain
New-AzStaticWebAppCustomDomain `
    -ResourceGroupName "portfolio-site-rg" `
    -Name "portfolio-loyd-johnson" `
    -DomainName "www.loydjohnson.com"

# Verify SSL certificate
Get-AzStaticWebAppCustomDomain `
    -ResourceGroupName "portfolio-site-rg" `
    -Name "portfolio-loyd-johnson" `
    -DomainName "www.loydjohnson.com"
```

### Environment Management
```powershell
# Create staging environment
New-AzStaticWebAppEnvironment `
    -ResourceGroupName "portfolio-site-rg" `
    -Name "portfolio-loyd-johnson" `
    -EnvironmentName "staging" `
    -Branch "develop"

# Configure environment variables
Set-AzStaticWebAppEnvironmentVariable `
    -ResourceGroupName "portfolio-site-rg" `
    -Name "portfolio-loyd-johnson" `
    -EnvironmentName "default" `
    -AppSettingName "NODE_ENV" `
    -AppSettingValue "production"
```

## GitHub Actions CI/CD Pipeline

### Workflow Configuration
```yaml
name: Azure Static Web Apps CI/CD

on:
  push:
    branches:
      - main
      - develop
  pull_request:
    types: [opened, synchronize, reopened, closed]
    branches:
      - main

jobs:
  build_and_deploy_job:
    if: github.event_name == 'push' || (github.event_name == 'pull_request' && github.event.action != 'closed')
    runs-on: ubuntu-latest
    name: Build and Deploy Job
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: true
          lfs: false

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm run test --if-present

      - name: Build application
        run: npm run build

      - name: Deploy to Azure Static Web Apps
        id: builddeploy
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}
          repo_token: ${{ secrets.GITHUB_TOKEN }}
          action: "upload"
          app_location: "."
          output_location: "dist"

  close_pull_request_job:
    if: github.event_name == 'pull_request' && github.event.action == 'closed'
    runs-on: ubuntu-latest
    name: Close Pull Request Job
    steps:
      - name: Close Pull Request
        id: closepullrequest
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}
          action: "close"
```

### Deployment Environments

#### Production Deployment (main branch)
- **URL**: https://www.loydjohnson.com
- **Trigger**: Push to `main` branch
- **Process**: Build → Test → Deploy → Smoke Test
- **Rollback**: Automatic on health check failure

#### Staging Deployment (develop branch)
- **URL**: https://staging.loydjohnson.com (preview URL)
- **Trigger**: Push to `develop` branch
- **Process**: Build → Test → Deploy to staging slot
- **Testing**: Full regression testing before promotion

#### Preview Deployments (Pull Requests)
- **URL**: Dynamic preview URL per PR
- **Trigger**: Opening or updating pull requests
- **Process**: Build → Deploy to temporary environment
- **Cleanup**: Automatic removal on PR close

## Build Process Optimization

### Vite Configuration
```javascript
// vite.config.js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  build: {
    outDir: 'dist',
    assetsDir: 'assets',
    sourcemap: true,
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          utils: ['lucide-react']
        }
      }
    }
  },
  base: '/'
})
```

### Performance Optimizations
- **Code Splitting**: Automatic chunk splitting for optimal loading
- **Asset Optimization**: Image compression and format conversion
- **Tree Shaking**: Unused code elimination
- **Minification**: JavaScript and CSS optimization
- **Gzip Compression**: Automatic compression by Azure CDN

## Monitoring and Observability

### Application Insights Integration
```powershell
# Create Application Insights instance
New-AzApplicationInsights `
    -ResourceGroupName "portfolio-site-rg" `
    -Name "portfolio-insights" `
    -Location "East US 2" `
    -Kind "web"

# Get instrumentation key
$insights = Get-AzApplicationInsights `
    -ResourceGroupName "portfolio-site-rg" `
    -Name "portfolio-insights"
Write-Host "Instrumentation Key: $($insights.InstrumentationKey)"
```

### Key Metrics Monitored
- **Page Load Performance**: First contentful paint, largest contentful paint
- **User Interactions**: Click-through rates, scroll depth, time on site
- **Error Tracking**: JavaScript errors, failed resource loads
- **Availability**: Uptime monitoring and alerting
- **Security**: SSL certificate expiration, security headers

### Health Checks
```yaml
# Azure health check configuration
health_check:
  path: "/"
  interval: 300
  timeout: 30
  retries: 3
  expected_status: 200
```

## Security Configuration

### Content Security Policy
```javascript
// Headers configuration in staticwebapp.config.json
{
  "globalHeaders": {
    "Content-Security-Policy": "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' https:",
    "X-Content-Type-Options": "nosniff",
    "X-Frame-Options": "DENY",
    "X-XSS-Protection": "1; mode=block",
    "Referrer-Policy": "strict-origin-when-cross-origin"
  }
}
```

### SSL/TLS Configuration
- **TLS Version**: 1.2 minimum required
- **Certificate Management**: Automatic renewal by Azure
- **HSTS**: HTTP Strict Transport Security enabled
- **Certificate Transparency**: Automatic CT log submission

## Disaster Recovery

### Backup Strategy
```powershell
# Export Static Web App configuration
$config = Get-AzStaticWebApp -ResourceGroupName "portfolio-site-rg" -Name "portfolio-loyd-johnson"
$config | ConvertTo-Json -Depth 10 | Out-File "backup-config.json"

# Backup custom domain configuration
$domains = Get-AzStaticWebAppCustomDomain -ResourceGroupName "portfolio-site-rg" -Name "portfolio-loyd-johnson"
$domains | Export-Csv "backup-domains.csv"
```

### Recovery Procedures
1. **Application Recovery**: Redeploy from Git repository
2. **Configuration Recovery**: Restore from exported configuration
3. **Domain Recovery**: Reconfigure custom domains from backup
4. **Data Recovery**: Restore from Azure Storage backup (if applicable)

## Cost Optimization

### Resource Monitoring
```powershell
# Get cost analysis for resource group
Get-AzConsumptionUsageDetail -ResourceGroupName "portfolio-site-rg" -StartDate (Get-Date).AddDays(-30) -EndDate (Get-Date)

# Set up cost alerts
New-AzConsumptionBudget `
    -ResourceGroupName "portfolio-site-rg" `
    -Name "portfolio-budget" `
    -Amount 50 `
    -Currency "USD" `
    -TimeGrain "Monthly"
```

### Free Tier Optimization
- **Static Web Apps Free Tier**: 100GB bandwidth, custom domains included
- **Application Insights**: 1GB free data ingestion per month
- **Azure CDN**: Free tier with basic caching rules

## Troubleshooting Guide

### Common Deployment Issues

#### Build Failures
```bash
# Check build logs in GitHub Actions
# Common issues:
# - Node.js version mismatch
# - Missing environment variables
# - Dependency conflicts

# Local debugging
npm install
npm run build
npm run preview
```

#### Custom Domain Issues
```powershell
# Verify DNS configuration
Resolve-DnsName www.loydjohnson.com -Type CNAME

# Check SSL certificate status
Get-AzStaticWebAppCustomDomain -ResourceGroupName "portfolio-site-rg" -Name "portfolio-loyd-johnson"
```

#### Performance Issues
- Check Application Insights for slow requests
- Analyze bundle size with `npm run build -- --analyze`
- Review CDN cache hit rates in Azure portal

### Support Escalation
- **Level 1**: Check GitHub Actions logs and Azure portal
- **Level 2**: Review Application Insights telemetry
- **Level 3**: Contact Azure support with diagnostics

## Learning Objectives

This deployment strategy provides experience with:
- **Cloud Infrastructure Management** using PowerShell and Azure CLI
- **CI/CD Pipeline Configuration** with GitHub Actions
- **Blue-Green Deployment Strategies** for zero-downtime releases
- **Monitoring and Observability** with Application Insights
- **Security Best Practices** for web application deployment
- **Cost Optimization** techniques for cloud resources
- **Disaster Recovery Planning** and backup strategies

---

*This deployment documentation demonstrates enterprise-grade cloud practices adapted for portfolio development and learning purposes.*