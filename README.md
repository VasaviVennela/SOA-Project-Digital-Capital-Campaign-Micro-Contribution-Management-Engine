# VentureSeed PS042 — Real-Time Microservices Crowdfunding Engine

This package provides the backend architecture for the VentureSeed frontend prototype:
- Eureka Service Discovery
- Spring Cloud API Gateway
- JWT authentication + BCrypt passwords
- Role-based access: BACKER / CREATOR / ADMIN
- Campaign Service
- Contribution Service
- Payment Service with safe mock payment processing
- OpenFeign inter-service communication
- Spring Cloud LoadBalancer
- STOMP/WebSocket real-time campaign updates
- MySQL database per service
- Docker Compose
- Postman collection
- A Base44-compatible frontend API adapter

## Services

| Service | Port |
|---|---:|
| Eureka Server | 8761 |
| API Gateway | 8080 |
| Auth Service | 8081 |
| Campaign Service | 8082 |
| Contribution Service | 8083 |
| Payment Service | 8084 |

## Quick start

### 1. Start PostgreSQL + services

Install Java 17+ and Docker Desktop. Maven 3.9+ is only needed if you want to rebuild the services.

```bash
docker compose up -d postgres
```

Run each command below in a separate PowerShell terminal from the backend project root, in order. Leave each terminal open:

```powershell
java '-Duser.timezone=Asia/Kolkata' -jar .\eureka-server\target\eureka-server-1.0.0.jar
java '-Duser.timezone=Asia/Kolkata' -jar .\auth-service\target\auth-service-1.0.0.jar
java '-Duser.timezone=Asia/Kolkata' -jar .\payment-service\target\payment-service-1.0.0.jar
java '-Duser.timezone=Asia/Kolkata' -jar .\campaign-service\target\campaign-service-1.0.0.jar
java '-Duser.timezone=Asia/Kolkata' -jar .\contribution-service\target\contribution-service-1.0.0.jar
java '-Duser.timezone=Asia/Kolkata' -jar .\api-gateway\target\api-gateway-1.0.0.jar
```

The timezone option is important when the Java runtime reports `Asia/Calcutta`, which PostgreSQL may reject. If you rebuild, run `mvn -B -DskipTests package` in each service folder first.

Open:
- Eureka: http://localhost:8761
- Gateway: http://localhost:8080

### 2. Frontend

Your existing React/Vite screens already call `base44.entities.*` and `base44.auth.*`.
Replace your current `src/api/base44Client.js` with:

`frontend-integration/base44Client.js`

Set:

```env
VITE_API_BASE_URL=http://localhost:8080
```

The adapter keeps the existing frontend calling style while routing requests to the Spring microservices.

### 3. Demo flow

Register:
POST /api/auth/register

Login:
POST /api/auth/login

Create campaign with CREATOR JWT:
POST /api/campaigns

Contribute with BACKER JWT:
POST /api/contributions

The Contribution Service:
1. validates the campaign
2. calls Payment Service
3. creates the contribution
4. calls Campaign Service to update the aggregate
5. Campaign Service broadcasts a WebSocket event

The campaign details page can therefore update without refresh.

## Demo payment

Payments are intentionally mocked. No real money is moved.

Supported demo methods:
- UPI
- CARD
- NET_BANKING
- WALLET

Any normal positive amount succeeds unless the request explicitly sends:
`"forceFailure": true`

## WebSocket

Connect to:

`ws://localhost:8080/ws`

Subscribe to:

`/topic/campaign/{campaignId}`

Example event:

```json
{
  "type": "CONTRIBUTION_SUCCESS",
  "campaignId": 1,
  "contributionId": 12,
  "amount": 500,
  "currentAmount": 15500,
  "backersCount": 21,
  "backerName": "Demo User"
}
```

## Important

The uploaded frontend snippets show the existing UI is tightly coupled to the Base44 SDK. The adapter in this package preserves those calls so you do not need to rewrite every page. The supplied snippets use Campaign and Contribution list/get/filter/subscribe plus authentication, which are covered by the adapter.

For production, add an external payment provider, HTTPS, secret management, refresh-token rotation, rate limiting, persistent message broker, audit logging, and centralized observability.
