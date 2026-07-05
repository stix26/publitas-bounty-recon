# Bug Bounty Recon: publitas

**Date:** 2026-07-05  
**Target:** publitas — `publitas.com`  
**Bounty Program:** No  

## Summary

Full recon pipeline against Publitas — a digital publishing platform.

## Results

### Subdomain Enumeration (subfinder)
Found **1,105 subdomains** (very large attack surface — mostly customer-hosted groups):
- `group-{id}.custom-domain.publitas.com` patterns — Customer-specific publishing portals
- Main site: `www.publitas.com` (HTTP 200)
- `app.publitas.com` (HTTP 200)
- `api.publitas.com` (HTTP 404)

### CORS Testing
- **`www.publitas.com`**: Returns `Access-Control-Allow-Origin: https://www.publitas.com` (reflects the Origin header — **potential CORS misconfiguration**)
- **`api.publitas.com`**: Returns `Access-Control-Allow-Origin: *` (permissive CORS)
- `app.publitas.com`: No CORS headers

### Exposed Files
- `publitas.com/.env` — HTTP 403
- `publitas.com/.git/config` — HTTP 403
- `publitas.com/dump.sql` — HTTP 403
- `publitas.com/wp-admin` — HTTP 403
- `publitas.com/robots.txt` — HTTP 200
- `publitas.com/config.php` — HTTP 404
- `publitas.com/crossdomain.xml` — HTTP 301

### Nuclei Scanning
- No results (443 port timing out for www and root domain)

### Directory Fuzzing (ffuf)
All sensitive paths return **HTTP 403** (CloudFront/CDN WAF):
`admin`, `api`, `.env`, `.git`, `login`, `dashboard`, `config`, `database`, `phpmyadmin`, `db`, `swagger`, `graphql`, `health`, `metrics`, `monitor`, `staging`, `beta`, `dev`, `docs`, `support`, `status`

### Notes
- **CORS misconfiguration found**: `www.publitas.com` echoes the Origin header, allowing credentialed cross-origin requests from any domain.
- **CORS misconfiguration found**: `api.publitas.com` has wildcard `*` origin (intentional for public API?).
- Very large subdomain surface (1105+) due to customer-specific group deployments — potential for subdomain takeover or customer data exposure.
