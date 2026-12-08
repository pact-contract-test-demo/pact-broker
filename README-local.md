## Demo: a local Pact Broker

The three repositories are expected side by side. The broker commands run in this directory, the consumer and provider commands in `example-consumer` and `example-provider` respectively. The `pact-client` service already carries the local broker URL and credentials.

Setup (in `pact-broker`):

```shell
docker network create pact-broker
docker compose up
```

The broker UI is at http://localhost:9292 (read/write: `agile-glue-rw` / `agile-glue-rw-pass`, read-only: `agile-glue-ro` / `agile-glue-ro-pass`).

If you have a volume from an older Postgres major version, start fresh with `docker compose down --volumes`.

## CLI (examples)

```shell
docker compose --profile cli run --rm pact-client pact-broker help
docker compose --profile cli run --rm pact-client pact-broker list-environments
```

## Consumer: publish

> in `example-consumer`

```shell
npm install
npm run test:pact
```

```shell
export PACT_PROVIDER=pactflow-example-provider
export PACTICIPANT="pactflow-example-consumer"
export ENVIRONMENT=production
export GIT_COMMIT=$(git rev-parse HEAD)
export GIT_BRANCH=$(git rev-parse --abbrev-ref HEAD)
docker compose --profile cli --file ../pact-broker/docker-compose.yaml run --rm --volume ${PWD}:/w pact-client \
  publish /w/pacts \
  --consumer-app-version ${GIT_COMMIT} \
  --branch ${GIT_BRANCH}
```

## Consumer: can-i-deploy

> it is expected to fail because the provider has not verified the pact(s), yet

```shell
export PACT_PROVIDER=pactflow-example-provider
export PACTICIPANT="pactflow-example-consumer"
export ENVIRONMENT=production
export GIT_COMMIT=$(git rev-parse HEAD)
export GIT_BRANCH=$(git rev-parse --abbrev-ref HEAD)
docker compose --profile cli --file ../pact-broker/docker-compose.yaml run --rm pact-client \
  broker can-i-deploy \
  --pacticipant ${PACTICIPANT} \
  --version ${GIT_COMMIT} \
  --to-environment ${ENVIRONMENT} \
  --retry-while-unknown 10 \
  --retry-interval 2
```

## Provider: verify

> in `example-provider`

```shell
npm install
```

```shell
export PACT_DO_NOT_TRACK=true
export PACT_BROKER_PUBLISH_VERIFICATION_RESULTS=true
export PACT_BROKER_BASE_URL="http://localhost:9292/"
export PACT_BROKER_USERNAME=agile-glue-rw
export PACT_BROKER_PASSWORD=agile-glue-rw-pass
export GIT_COMMIT=$(git rev-parse HEAD)
export GIT_BRANCH=$(git rev-parse --abbrev-ref HEAD)
npm run test
```

## Provider: can-i-deploy

```shell
export PACTICIPANT="pactflow-example-provider"
export ENVIRONMENT=production
export PACT_DO_NOT_TRACK=true
export PACT_BROKER_BASE_URL="http://localhost:9292/"
export PACT_BROKER_USERNAME=agile-glue-rw
export PACT_BROKER_PASSWORD=agile-glue-rw-pass
export GIT_COMMIT=$(git rev-parse HEAD)
export GIT_BRANCH=$(git rev-parse --abbrev-ref HEAD)
docker compose --profile cli --file ../pact-broker/docker-compose.yaml run --rm pact-client \
  broker can-i-deploy \
  --pacticipant ${PACTICIPANT} \
  --version ${GIT_COMMIT} \
  --to-environment ${ENVIRONMENT}
```

## Provider: deploy

> assumes another task with the actual deployment just before the "record-deployment" step below

```shell
export PACTICIPANT="pactflow-example-provider"
export ENVIRONMENT=production
export PACT_DO_NOT_TRACK=true
export PACT_BROKER_BASE_URL="http://localhost:9292/"
export PACT_BROKER_USERNAME=agile-glue-rw
export PACT_BROKER_PASSWORD=agile-glue-rw-pass
export GIT_COMMIT=$(git rev-parse HEAD)
export GIT_BRANCH=$(git rev-parse --abbrev-ref HEAD)
docker compose --profile cli --file ../pact-broker/docker-compose.yaml run --rm pact-client \
  broker record-deployment \
  --pacticipant ${PACTICIPANT} \
  --version ${GIT_COMMIT} \
  --environment ${ENVIRONMENT}
```

> Consumer: "can-i-deploy" should now succeed (see above)

## Consumer: deploy

> assumes another task with the actual deployment just before the "record-deployment" step below

```shell
export PACT_PROVIDER=pactflow-example-provider
export PACTICIPANT="pactflow-example-consumer"
export ENVIRONMENT=production
export GIT_COMMIT=$(git rev-parse HEAD)
export GIT_BRANCH=$(git rev-parse --abbrev-ref HEAD)
docker compose --profile cli --file ../pact-broker/docker-compose.yaml run --rm pact-client \
  broker record-deployment \
  --pacticipant ${PACTICIPANT} \
  --version ${GIT_COMMIT} \
  --environment ${ENVIRONMENT}
```

## Demo: a breaking contract change

> requires the steps above, so that a consumer and a provider version are recorded as deployed to production

The branch `demo/breaking-change-payment-type` exists in both repositories ([consumer PR](https://github.com/pact-contract-test-demo/example-consumer/pull/2), [provider PR](https://github.com/pact-contract-test-demo/example-provider/pull/2)): the consumer now expects `payment_type` instead of `type`, the provider adds `payment_type`.

1. Consumer: `git checkout demo/breaking-change-payment-type`, then run "Consumer: publish" and "Consumer: can-i-deploy" above.
   `can-i-deploy` says no: the provider version in production has not verified the changed pact.
2. Provider on `main`: run "Provider: verify".
   The build stays green: the changed pact is verified as a pending/WIP pact and fails with `Actual map is missing the following keys: payment_type`, but does not fail the build.
3. Provider: `git checkout demo/breaking-change-payment-type`, then run "Provider: verify", "Provider: can-i-deploy" and "Provider: deploy".
   The provider supports both `type` and `payment_type`, so it is compatible with the consumer in production and with the changed pact.
4. Consumer: run "Consumer: can-i-deploy" again: it now says yes.

## Broker

Shutdown/cleanup:

```shell
docker compose down --remove-orphans --volumes
docker network rm pact-broker
```
