---
title: "Week 11 Worklog"
date: 2026-04-17
weight: 2
chapter: false
pre: " <b> 1.11. </b> "
---
### Week 11 Objectives:
* Deploy frontend production to Amplify Hosting.
* Enable WAF edge protection; perform E2E testing on the live URL.

### Tasks to be implemented:
| Day | Tasks | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| Fri | - npm run build production.<br>- Script deploy-hosting.ps1 upload zip Amplify. | 26/06/2026 | 26/06/2026 | Amplify Hosting |
| Mon | - Confirm live URL main.d2zv6ka00i1nyo.amplifyapp.com.<br>- Sync FRONTEND_URL / VNPay return URL. | 29/06/2026 | 29/06/2026 | Amplify Console |
| Tue | - Create WAF Web ACL (CloudFront / us-east-1).<br>- Enable managed rules; attach firewall to Amplify. | 30/06/2026 | 30/06/2026 | AWS WAF |
| Wed | - E2E Test: browse movies → seats → VNPay → tickets.<br>- Check Admin + /health on production. | 01/07/2026 | 01/07/2026 | Live app |
| Thu | - Public GitHub repo; update README / DEPLOY docs.<br>- Document architecture and operational checklist. | 02/07/2026 | 02/07/2026 | GitHub |

### Week 11 Achievements:
* Frontend production is stable on Amplify Hosting + WAF.
* E2E booking flow runs successfully in the live environment.