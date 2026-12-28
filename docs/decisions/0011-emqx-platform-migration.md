# Decision 0011: EMQX platform migration

Status: accepted
Date: 2026-12-19

## Context

The Vazon V3 controller has been moved from HiveMQ Cloud to EMQX Cloud, and
controller telemetry is arriving at the new platform. The PWA must use the
same platform while retaining its existing prototype credentials and MQTT
contract.

## Decision

Vazon V3 uses EMQX Cloud as its active MQTT platform. The PWA connects over
secure MQTT WebSockets at:

```text
wss://ue7f0171.aka.eu-central-1.emqxsl.com:8084/mqtt
```

The existing dedicated PWA username and password, topic namespace, QoS, serial
number selection, and reconnect behavior are unchanged. This decision
supersedes the HiveMQ Cloud provider selection in Decision 0005; the direct
browser MQTT access and prototype credential tradeoff from that decision
remain in force.

No firmware change is part of this repository migration.

## Consequences

PWA deployments use EMQX Cloud after the service-worker cache update. The PWA
credential remains visible in browser assets and must still be replaced before
public or customer deployment.

Controller telemetry on EMQX has been reported as operational. PWA connection,
state reception, and command round trips still require verification after the
updated PWA is deployed.
