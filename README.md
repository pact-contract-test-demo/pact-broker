# pact-broker

Overview of the contract testing demo with [Pact](https://docs.pact.io/): the concept, the CI flows and a self-hosted Pact Broker.

## Repositories

| Repository | Role |
|---|---|
| [pact-broker](https://github.com/pact-contract-test-demo/pact-broker) (this one) | Concept, CI flows, Pact Broker via Docker Compose, step-by-step demo commands |
| [example-consumer](https://github.com/pact-contract-test-demo/example-consumer) | React app; its Pact tests generate the contract (pact) and publish it |
| [example-provider](https://github.com/pact-contract-test-demo/example-provider) | Express API; verifies the pacts of its consumers and publishes the results |

Clone the three repositories side by side: the demo commands use `../pact-broker/docker-compose.yaml` from within the consumer and provider directories.

## Concepts

- **Consumer test:** the consumer tests its API client against a Pact mock server. The interactions it expects are written to a pact file: the contract.
- **Pact Broker:** stores the pacts and the verification results, and knows which application version is deployed to which environment.
- **Provider verification:** the provider replays the interactions of its consumers' pacts against its real implementation (with provider states to set up test data) and publishes the result.
- **Versions:** every application version is the git commit sha, with the git branch attached. The broker can then answer questions per commit and per branch.
- **Consumer version selectors:** which pacts a provider verifies, here: the latest pact from each consumer's main branch, the pacts of deployed consumer versions, and pacts from a consumer branch with the same name as the provider branch.
- **Pending and WIP pacts:** a new or changed pact does not break the provider build until the provider has verified it successfully once. This lets consumers publish a changed contract without blocking the provider.
- **`can-i-deploy`:** before deploying, each pipeline asks the broker whether this version is compatible with the versions currently deployed in the target environment.
- **`record-deployment`:** after deploying, each pipeline tells the broker which version now runs in which environment.
- **Webhook `contract_requiring_verification_published`:** when a consumer publishes a changed pact, the broker triggers a provider build that verifies just that pact, so the consumer's `can-i-deploy` gets an answer quickly.

## Demos

- see [README-local.md](README-local.md) for a local setup, including a breaking contract change
- see [README-remote.md](README-remote.md) for a remote setup including webhooks

## Flows: Consumer

> with a changed contract

```mermaid
sequenceDiagram
    participant ConsumerCI as Consumer CI
    participant PactBroker as Pact Broker
    participant ProviderCI as Provider CI

    ConsumerCI-->>ConsumerCI: test, create contracts
    ConsumerCI->>PactBroker: publish contract
    PactBroker->>+ProviderCI: webhook: verify changes
    ProviderCI->>+PactBroker: fetch contracts
    PactBroker-->>-ProviderCI: contracts requiring verification
    ConsumerCI->>+PactBroker: can-i-deploy
    ProviderCI-->>ProviderCI: verify
    ProviderCI-->>-PactBroker: publish results
    PactBroker-->>-ConsumerCI: verified (or timeout)
    ConsumerCI-->>ConsumerCI: deploy
    ConsumerCI->>+PactBroker: record-deployment
```

> without changed contracts

```mermaid
sequenceDiagram
    participant ConsumerCI as Consumer CI
    participant PactBroker as Pact Broker
    participant ProviderCI as Provider CI

    ConsumerCI-->>ConsumerCI: test, create contracts
    ConsumerCI->>PactBroker: publish contract
    ConsumerCI->>+PactBroker: can-i-deploy
    PactBroker-->>-ConsumerCI: verified
    ConsumerCI-->>ConsumerCI: deploy
    ConsumerCI->>+PactBroker: record-deployment
```

## Flows: Provider

> with a changed contract

```mermaid
sequenceDiagram
    participant ConsumerCI as Consumer CI
    participant PactBroker as Pact Broker
    participant ProviderCI as Provider CI

    ProviderCI-->>ProviderCI: test
    ProviderCI->>+PactBroker: fetch contracts
    PactBroker-->>-ProviderCI: contracts requiring verification
    ProviderCI-->>ProviderCI: verify
    ProviderCI->>PactBroker: publish results
    ProviderCI->>PactBroker: can-i-deploy
    ProviderCI-->>ProviderCI: deploy
    ProviderCI->>+PactBroker: record-deployment
```

> without changed contracts

```mermaid
sequenceDiagram
    participant ConsumerCI as Consumer CI
    participant PactBroker as Pact Broker
    participant ProviderCI as Provider CI

    ProviderCI-->>ProviderCI: test
    ProviderCI->>+PactBroker: fetch contracts
    PactBroker-->>-ProviderCI: contracts requiring verification
    ProviderCI->>PactBroker: can-i-deploy
    ProviderCI-->>ProviderCI: deploy
    ProviderCI->>+PactBroker: record-deployment
```

## Adopting Pact in your own services

A checklist for moving from this demo to real repositories:

1. **Pick one consumer/provider pair** with an HTTP API between them and agree on the pacticipant names (the `consumer`/`provider` names in the tests); they are the keys in the broker.
2. **Run a Pact Broker** reachable from all CI pipelines, with basic auth: read/write credentials for CI, read-only credentials for developers. The [docker-compose.yaml](docker-compose.yaml) shows the configuration; for production use a persistent database and HTTPS.
3. **Consumer:** write Pact tests for the API client (the interactions the consumer really uses, not the whole API). In CI, publish the pact with the git sha as version and the git branch.
4. **Provider:** add a verification test that fetches the pacts from the broker with consumer version selectors, enables pending and WIP pacts, sets up test data with provider states, and publishes the results (only from CI).
5. **Both pipelines:** run `can-i-deploy --to-environment <env>` before each deployment and `record-deployment` after it. Create the environments in the broker once (`test` and `production` exist by default).
6. **Webhook:** create the `contract_requiring_verification_published` webhook that triggers the provider's verification workflow (see [README-remote.md](README-remote.md) and the provider's `contract_requiring_verification_published.yml`).
7. **Start small:** begin with one interaction, let the pipelines run, then extend the contract.

## Links

- https://docs.pact.io/pact_broker
- https://docs.pact.io/getting_started/versioning_in_the_pact_broker
- https://docs.pact.io/pact_broker/advanced_topics/consumer_version_selectors
- https://docs.pact.io/pact_broker/advanced_topics/pending_pacts
- https://docs.pact.io/pact_broker/advanced_topics/wip_pacts
- https://docs.pact.io/pact_broker/can_i_deploy
- https://docs.pact.io/pact_broker/webhooks
- https://docs.pact.io/pact_broker/webhooks/template_library
- https://docs.pact.io/pact_broker/webhooks#example-cicd-and-webhook-configuration
- https://github.com/pact-foundation/pact_broker
- https://github.com/pact-foundation/pact_broker-client
- https://github.com/pact-foundation/pact-broker-docker
- https://docs.pactflow.io/docs/workshops/ci-cd (PactFlow workshop the example repositories are based on)
