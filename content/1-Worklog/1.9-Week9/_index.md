---
title: "Week 9 Worklog"
date: 2026-04-17
weight: 1
chapter: false
pre: " <b> 1.9. </b> "
---
### Week 9 Objectives:
* Build serverless backend: API Gateway, Lambda, DynamoDB, SQS.
* Finalize seat locking flow and asynchronous booking creation.

### Tasks to be implemented:
| Day | Tasks | Start Date | Completion Date | Reference Material |
| :--- | :--- | :--- | :--- | :--- |
| Fri | - Add booking-api Lambda + HTTP API (movie-booking-api).<br>- Route GET /health, ANY /{proxy+}. | 12/06/2026 | 12/06/2026 | API Gateway HTTP API |
| Mon | - Create DynamoDB BookingStoreTable (pk/sk, TTL).<br>- Map Amplify Data tables (Movie, Booking, Ticket…). | 15/06/2026 | 15/06/2026 | DynamoDB single-table |
| Tue | - Create SQS BookingQueue + DLQ.<br>- Lambda booking-worker consume queue. | 16/06/2026 | 16/06/2026 | SQS + Lambda ESM |
| Wed | - API lock seats / create booking.<br>- Update VITE_API_URL from amplify_outputs.json. | 17/06/2026 | 17/06/2026 | Project backend.ts |
| Thu | - Test /health, /movies, lock seats on sandbox.<br>- Review least privilege IAM role for Lambda. | 18/06/2026 | 18/06/2026 | AWS Console |

### Week 9 Achievements:
* Serverless backend operational: API → Lambda → DynamoDB / SQS.
* Synchronous ticketing flow + asynchronous worker running on sandbox.
