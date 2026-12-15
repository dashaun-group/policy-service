# policy-service

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/dashaun-group/policy-service/badge)](https://scorecard.dev/viewer/?uri=github.com/dashaun-group/policy-service) [![CodeQL](https://github.com/dashaun-group/policy-service/actions/workflows/codeql.yml/badge.svg)](https://github.com/dashaun-group/policy-service/actions/workflows/codeql.yml) [![Known Vulnerabilities](https://snyk.io/test/github/dashaun-group/policy-service/badge.svg)](https://snyk.io/test/github/dashaun-group/policy-service) [![Security Policy](https://img.shields.io/badge/Security-Policy-blue?logo=github)](https://github.com/dashaun-group/policy-service/security/policy)
![Java 8](https://img.shields.io/badge/Java-8-b07219?logo=openjdk&logoColor=white) ![Spring Boot 2.7.0](https://img.shields.io/badge/Spring%20Boot-2.7.0-6db33f?logo=springboot&logoColor=white) ![Spring Cloud 2021.0.3](https://img.shields.io/badge/Spring%20Cloud-2021.0.3-6db33f?logo=spring&logoColor=white)

**Policy administration for the dashaun-group insurance platform.** Once a quote is approved, this service holds the policy of record.

> Part of **[dashaun-group](https://github.com/dashaun-group)**, a Spring Cloud microservices platform on Java 8 and Spring Boot 2.7, built as the baseline for live [Spring Application Advisor](https://enterprise.spring.io/spring-application-advisor) upgrade demos.
>
> [api-gateway](https://github.com/dashaun-group/api-gateway) · [eureka-server](https://github.com/dashaun-group/eureka-server) · [customer-service](https://github.com/dashaun-group/customer-service) · [quote-service](https://github.com/dashaun-group/quote-service) · [underwriting-service](https://github.com/dashaun-group/underwriting-service) · **policy-service** · [payment-service](https://github.com/dashaun-group/payment-service) · [claims-service](https://github.com/dashaun-group/claims-service)

## Where it fits

policy-service registers with [eureka-server](https://github.com/dashaun-group/eureka-server) on startup. The [api-gateway](https://github.com/dashaun-group/api-gateway) routes `/api/policies/**` to it by name (`lb://policy-service`), so on Cloud Foundry it only needs the internal route `policy-service.apps.internal`.

```mermaid
flowchart LR
    user(["Client"])
    gw["api-gateway"]
    eureka[("eureka-server")]
    svc["<b>policy-service</b><br/>/api/policies"]

    user -->|"/api/policies/**"| gw
    gw -->|"lb://policy-service"| svc
    svc -.->|register| eureka
    gw -.->|discover| eureka

    classDef me fill:#14361f,stroke:#6db33f,color:#ecfdf5,stroke-width:3px
    classDef other fill:#111827,stroke:#4b5563,color:#e5e7eb
    class svc me
    class user,gw,eureka other
```

## Its role in the story

Policy `PL-40012` belongs to customer `C-1001` from [customer-service](https://github.com/dashaun-group/customer-service) and was issued from quote `Q-2026-0117` in [quote-service](https://github.com/dashaun-group/quote-service) after [underwriting-service](https://github.com/dashaun-group/underwriting-service) accepted the risk. It is an active `AUTO-PLUS` policy for calendar year 2026 at $184.50 a month. Both [payment-service](https://github.com/dashaun-group/payment-service) and [claims-service](https://github.com/dashaun-group/claims-service) reference this policy number.

```mermaid
flowchart LR
    customer["customer-service<br/>C-1001"]
    quote["quote-service<br/>Q-2026-0117"]
    underwriting["underwriting-service<br/>ACCEPT"]
    policy["policy-service<br/>PL-40012"]
    payment["payment-service<br/>$184.50/mo"]
    claims["claims-service<br/>CL-90021"]

    customer --> quote --> underwriting --> policy --> payment
    policy --> claims

    classDef me fill:#14361f,stroke:#6db33f,color:#ecfdf5,stroke-width:3px
    classDef other fill:#111827,stroke:#4b5563,color:#e5e7eb
    class customer,quote,underwriting,policy,payment,claims other
    class policy me
```

The services do not call each other and there is no database. Every response is static JSON, which keeps the demo fast and predictable while the IDs still line up across services. The [organization overview](https://github.com/dashaun-group#the-business-story) tells the whole story.

## Endpoints

| Method | Path | Returns |
| :--- | :--- | :--- |
| GET | `/api/policies` | All policies |
| GET | `/api/policies/{number}` | One policy with product, status, term, premium, and originating quote |
| GET | `/actuator/health` | Health check used by Cloud Foundry |
| GET | `/actuator/info` | Spring Boot version, Java runtime, start time, and uptime |
| GET | `/actuator/metrics/{name}` | Standard Actuator metrics; the gateway dashboard reads `application.ready.time` and `jvm.memory.used` |

Example through the gateway:

```bash
curl http://localhost:8080/api/policies/PL-40012
```

```json
{"number":"PL-40012","customerId":"C-1001","product":"AUTO-PLUS","status":"ACTIVE","effective":"2026-01-01","expires":"2026-12-31","monthlyPremium":184.50,"quoteId":"Q-2026-0117"}
```

## What `/actuator/info` reports

This is the data behind the [gateway dashboard](https://github.com/dashaun-group/api-gateway#the-live-dashboard), and the evidence that an upgrade really happened:

```json
{
  "spring": { "boot": { "version": "2.7.0" } },
  "java": { "version": "1.8.0_<update>", "vendor": "<vendor>", "vm": "<vm name>" },
  "startup": { "startedAt": "4:34PM on October 6, 2026", "epochMillis": 1791322440000, "uptimeSeconds": 42 }
}
```

## Configuration

| Property | Environment variable | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `server.port` | `PORT` | `8080` | HTTP port; Cloud Foundry sets `PORT` |
| `eureka.client.serviceUrl.defaultZone` | `EUREKA_URL` | `http://eureka-server.apps.internal:8080/eureka` | Where to find the registry |
| `eureka.instance.hostname` | `EUREKA_INSTANCE_HOSTNAME` | `policy-service.apps.internal` | Hostname this instance registers with |
| `demo.timezone` | | `America/Chicago` | Time zone for `startup.startedAt` |

## Built with

- Spring Boot 2.7.0 on Java 8 (Spring Web MVC)
- Spring Cloud Netflix Eureka client (Spring Cloud 2021.0.3)
- Spring Boot Actuator with custom `InfoContributor` beans for Spring Boot version, Java runtime, and startup time

## Run locally

Start [eureka-server](https://github.com/dashaun-group/eureka-server) on port 8090 first, then run this service on a free port:

```bash
PORT=8081 EUREKA_URL=http://localhost:8090/eureka EUREKA_INSTANCE_HOSTNAME=localhost ./mvnw spring-boot:run
curl http://localhost:8081/api/policies/PL-40012
```

The [organization overview](https://github.com/dashaun-group#run-it-locally) has the full start order for the platform.

## Deploy to Cloud Foundry

```bash
./mvnw package && cf push
cf add-network-policy policy-service eureka-server --port 8080 --protocol tcp
cf add-network-policy api-gateway policy-service --port 8080 --protocol tcp
```

[`manifest.yml`](manifest.yml) uses the Java buildpack with a JRE 8, 1G of memory, an HTTP health check on `/actuator/health`, and the internal-only route `policy-service.apps.internal`.

## In the upgrade demo

Like every application in the platform, this one starts on Java 8, Spring Boot 2.7.0, and Spring Cloud 2021.0.3. [Spring Application Advisor](https://enterprise.spring.io/spring-application-advisor) builds an upgrade plan for it, applies each step as reviewable code changes, and the service is pushed again. Policy administration is the system of record in most insurance portfolios, and it is usually the one still running on an old stack, so it is a good place to talk about what staying on Java 8 and Spring Boot 2.7 costs over time. The [organization overview](https://github.com/dashaun-group#the-upgrade-demo) walks through the full flow.

## Security

See [SECURITY.md](SECURITY.md) to report a vulnerability privately. CodeQL and OpenSSF Scorecard run on every push to `main`.

---

<sub>Built and maintained by [DaShaun Carter](https://dashaun.com), Spring Developer Advocate at Broadcom. More talks, workshops, and demos at [dashaun.com](https://dashaun.com). The company, people, and data in this platform are fictional.</sub>
