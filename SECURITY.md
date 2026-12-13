# Security policy

## Supported versions
Only the latest release and the `main` branch receive fixes.

## Reporting a vulnerability
Please do not open a public issue. Write to **info@astroletra.com** with the subject "Security: astroletra-calc", a description and, if possible, steps to reproduce. You will get an answer within 72 hours, and a fix or a plan within 14 days.

The service compares the `X-Calc-Key` header in constant time and refuses every route but `/v1/health` when `CALC_KEY` is not set. Reports about authentication, request size limits, PDF rendering (WeasyPrint) and denial of service are especially welcome.
