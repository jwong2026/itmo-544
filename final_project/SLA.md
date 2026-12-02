Date Created: November 24, 2026\
Date Updated: December 1, 2026
# SLA

## Open-Meteo (Free Tier Plan)
- Less than 10'000 API calls per day, 5'000 per hour and 600 per minute.
- Rate limits are applied by IP addresses and application.

| | Free / Open-Access |
| - | ---------------- |
| Commerical use | X |
| Minutely Limit | 600 calls / min |
| Hourly Limit | 5,000 calls / hour |
| Daily Limit | 10,000 calls / day |
| Monthly Limit | 300,000 calls / month |

Reference: https://open-meteo.com/en/terms

## National Weather Service
There is no paid tiers for this service. 
- No Uptime Guarantees.
- Rate limits: if hit a rate limit, requests typically recover after waiting about 5 seconds.

Reference: https://www.weather.gov/documentation/services-web-api

## Zippopotam.us
There is no paid tiers for this service.
- No Uptime Guarantees.
- Rate limits: if hit a rate limit, requests typically recover after waiting about 5 seconds.

Reference: https://freeapihub.com/apis/zippopotamus-api

## Gemini Model: 3.1 Flash-Lite (Free Tier)
Any of those below in the table hit first to reach a number of limit then the API Key will temporarily pause and return a `429 Too Many Requests` error until the minute or day resets. 

| | Free / Open-Access |
| - | ---------------- |
| Requests Per Minute | 15 |
| Tokens Per Minute | 250,000 |
| Requests Per Day | 500 reset every 24 hours |

Reference: these limits are found on the Google AI Studio -> Dashboard -> "Rate Limit" under Usuage & Billing.

## AWS (Free-Tier)
| Service Name | Free Tier Coverage | Key Rate Limits / Quotas | Monthly Uptime SLA |
| ------------ | ------------------ | ------------------------ | ------------------ |
| DynamoDB | Free. 25GB storage and 25 R/W Capacity Units | Default 40,000 RCU / 40,000 WCU per table in on-demand mode, or set via  | N/A |
| EC2 Autoscaling | Free | Default 200 Auto Scaling groups per region and strict API rate limits on `Describe` calls. | N/A |
| EC2 | Covered by $200 Credits (up to 6 months) for t3.micro | Dynamic vCPU limits | 99.5% (Single Instance) |
| RDS | Covered by $200 Credits (up to 6 months) for dbt4g.micro | Default 40 DB instances per region | No SLA (Single-AZ instances) |
| ELBv2 (ALB) | Covered by $200 Credits (up to 6 months) | Default 50 load balancers per region and 100 target groups per load balancer. | 99.99% SLA for Application for Network Load Balancers. |

Reference: https://docs.aws.amazon.com/general/latest/gr/aws_service_limits.html